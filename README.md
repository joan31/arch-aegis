# 🛡️ Arch Aegis — Secure & Resilient Arch Linux

> A modern and minimal Arch Linux installation guide focused on security, reliability, simplicity and system recovery.

![Linux](https://img.shields.io/badge/OS-Linux-black?style=flat-square&logo=linux&logoColor=white)
![Arch Linux](https://img.shields.io/badge/Distro-Arch-blue?style=flat-square&logo=arch-linux)
![EFI](https://img.shields.io/badge/Firmware-EFI-white?style=flat-square&logo=rocket&logoColor=white)
![UKI](https://img.shields.io/badge/Boot-UKI-purple?style=flat-square&logo=linuxfoundation&logoColor=white)
![LUKS2 + TPM2](https://img.shields.io/badge/Encryption-LUKS2%20%2B%20TPM2-orange?style=flat-square&logo=cryptpad&logoColor=white)
![Secure Boot](https://img.shields.io/badge/Secure%20Boot-Enabled-teal?style=flat-square&logo=socket&logoColor=white)
![BTRFS](https://img.shields.io/badge/Filesystem-BTRFS-deepskyblue?style=flat-square&logo=buffer&logoColor=white)
![Systemd](https://img.shields.io/badge/Init-Systemd-slateblue?style=flat-square&logo=circle&logoColor=white)
![zRam](https://img.shields.io/badge/zRam-Enabled-limegreen?style=flat-square&logo=cashapp&logoColor=white)
![Snapper](https://img.shields.io/badge/Snapper-Enabled-darkslategray?style=flat-square&logo=simpleicons&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square&logo=open-source-initiative)](LICENSE)

<p align="center">
  <img src="assets/arch-aegis-readme.png" alt="Arch Aegis">
</p>

**Arch Aegis** is a reference architecture and step-by-step installation guide for building a **secure, resilient and recoverable Arch Linux system**.

The project favors a minimal and coherent design where each component has a clearly defined purpose, with particular attention to **system integrity, predictable boot behavior, maintainability and recovery after failure**.

> 🛡️ **Aegis** — A system designed not only to run securely, but to recover cleanly when something goes wrong.

> 🛡️ Built on: **EFI**, **UKI**, **LUKS2 + TPM2**, **Secure Boot**, **BTRFS**, **Systemd init**, **zRAM**, **snapper**

---

## 📚 Table of Contents

- [🎯 Overview](#-overview)
- [⚙️ Features](#️-features)
- [📦 Project Structure](#-project-structure)
- [🗂️ Disk Layout & Subvolume Architecture](#️-disk-layout--subvolume-architecture)
- [🔧 Mount Options Summary](#-mount-options-summary)
- [📖 Manual Installation (Step-by-step)](#-manual-installation-step-by-step)
- [🛟 Disaster Recovery — Restore a BTRFS Snapshot & EFI Backup](#-disaster-recovery--restore-a-btrfs-snapshot--efi-backup)
- [❓ FAQ](#-faq)
- [🛠 Requirements](#-requirements)
- [📜 License](#-license)
- [👤 Author](#-author)

---

## 🎯 Overview

**Arch Aegis** is not a distribution or a preconfigured Arch setup — it's a **step-by-step installation guide** for building a modern, secure and resilient Arch Linux system from scratch.

Built upon the foundations of the original 🏰 **Arch Fortress** project and refined through the experience gained with 🏰 **Arch Fortress: Reforged**, Aegis represents a more mature and carefully engineered approach to building a **clean, predictable and recoverable Arch Linux system**.

Designed around **security, reliability, simplicity and system recovery**, it combines modern security technologies with **BTRFS snapshot capabilities** to provide multiple layers of protection against system and kernel-related failures.

- 🧊 **BTRFS** with a carefully designed subvolume layout and **snapper** for system snapshots and rollback
- 🔐 **LUKS2** encrypted system volume with **TPM2** auto-unlocking and passphrase fallback
- 🚀 **Direct EFI boot** using a signed **Unified Kernel Image (UKI)** — no traditional bootloader required
- 💥 Full **Secure Boot** support with custom keys managed by `sbctl`
- 🧠 Modern `mkinitcpio` using **systemd init hooks**, with direct UKI generation through `ukify` and **signed PCR policies**
- 🧵 **zRAM** enabled for fast compressed in-memory swap
- 💾 Encrypted **swap file** on BTRFS as zRAM fallback
  - Uses a transient encryption key generated at boot from `/dev/urandom`
  - ⚠️ Hibernation is not possible (non-persistent encryption key)
- 🛟 **Fallback UKI** for boot recovery
- 🗄️ **Automatic EFI partition backup** with a rolling history of previous backups
- 🔄 **Layered recovery** combining BTRFS system snapshots, a recovery UKI and EFI backups

---

## ⚙️ Features

### 🔐 Security
- Encrypted BTRFS system volume with **LUKS2 + TPM2**
- Fallback passphrase support
- **Secure Boot** enabled with custom enrolled keys
- Boot chain based on **signed Unified Kernel Images**
- **Signed PCR policies** embedded in UKIs using `ukify` and `systemd-measure`

### 🧊 Filesystem
- **BTRFS** with a carefully designed subvolume layout
- The `@` root subvolume contains the system and is the **only subvolume managed by snapper and included in system snapshots**
- Snapshots of `@` provide a consistent restore point for the system
- Additional subvolumes are deliberately separated from `@` to exclude non-system or independently managed data from snapshots:
  - `@home`
  - `@cache`
  - `@log`
  - `@tmp`
  - `@srv`
  - `@virt`
  - `@games`
  - `@snapshots`
  - `@efibck`
  - `@swap`
- `/var/lib` remains part of `@`, allowing system state and package-related data to be restored consistently
- Dedicated subvolume for the BTRFS swap file
- **zRAM** enabled to provide fast compressed RAM-based swap
- Encrypted **swap file** as a fallback to zRAM

### ⚙️ Boot Process
- **No traditional bootloader** — no GRUB or systemd-boot
- EFI directly loads a **signed Unified Kernel Image (UKI)**
- UKIs are generated with `mkinitcpio` and assembled using `ukify`
- Direct UKI generation without persistent standalone initramfs images
- Automatic Secure Boot signing using `sbctl`
- UKIs contain:
  - Kernel
  - Initramfs
  - Kernel command line
  - CPU microcode
  - Signed PCR policies

### 🧠 Init System
- `mkinitcpio` using:
  - `systemd`
  - `sd-vconsole`
  - `sd-encrypt`
  - `sd-shutdown`
- No legacy hooks such as `udev`, `usr`, `resume`, `keymap`, `consolefont`, or `encrypt`
- A modern and streamlined initramfs based on systemd

### 🛟 UKI Recovery
- **Fallback UKI** built with a more generic initramfs for recovery
- Provides a recovery boot option if the normal **UKI** fails to boot correctly, particularly in cases where the default initramfs lacks the hardware support required to boot the system
- Can be used to boot the system and perform recovery operations when the normal boot path is broken
- Works alongside **BTRFS snapshots** to restore the system to a previous known-good state

### 🗄️ Automatic EFI Partition Backup
- The `/efi` EFI System Partition (ESP) is automatically backed up before relevant system updates
- Backups are stored in `/.efibackup`
- A rolling history of the **3 most recent EFI backups** is maintained
- Provides an additional recovery layer in case of EFI or UKI-related issues

### 🔄 System Recovery
- **BTRFS snapshots of `@`** provide restore points for the complete system state contained within the root subvolume
- **Fallback UKI** provides a generic bootable recovery environment
- **EFI backups** allow restoration of previous EFI and UKI states
- The combination of these layers provides a recovery path for failed kernel or system updates
- Non-system data such as `/home`, VM images, games, logs, caches and temporary files remain outside the `@` snapshot scope

---

## 📦 Project Structure

<details>
<summary>📁 <code>arch-aegis/</code> (click to expand)</summary>

```text
arch-aegis/
├── assets/
|   └── arch-aegis-readme.png
├── 01-aegis-bootstrap.sh
├── LICENSE
└── README.md
```

</details>

---

## 🗂️ Disk Layout & Subvolume Architecture

> This is the storage layout used by **Arch Aegis**, based on a secure and flexible setup combining LUKS2, BTRFS, and EFI boot with UKI.

### 💽 Partition Table (GPT - `/dev/nvme0n1`)

| Partition        | Type              | FS    | Mount Point | Size | Description                         |
|------------------|-------------------|-------|-------------|------|-------------------------------------|
| `/dev/nvme0n1p1` | EFI System (ef00) | FAT32 | `/efi`      |  1G  | EFI System Partition (boot via UKI) |
| `/dev/nvme0n1p2` | Linux LUKS (8309) | LUKS2 | [LUKS]      | ~2TB | Encrypted root volume               |

---

### 🔐 Encrypted Storage

- `/dev/nvme0n1p2` is encrypted using **LUKS2** with **TPM2** auto-unlocking.
- Opened as `/dev/mapper/cryptarch`.
- Inside: **BTRFS** filesystem with multiple subvolumes

---

### 🌳 BTRFS Subvolume Layout

| Subvolumes   | Mount Point               | Description                       |
|--------------|---------------------------|-----------------------------------|
| `@`          | `/`                       | Root system                       |
| `@home`      | `/home`                   | User data                         |
| `@cache`     | `/var/cache`              | System cache                      |
| `@log`       | `/var/log`                | System logs                       |
| `@tmp`       | `/var/tmp`                | Temporary files                   |
| `@srv`       | `/srv`                    | Server data                       |
| `@virt`      | `/var/lib/libvirt/images` | Virtual machines                  |
| `@games`     | `/opt/games`              | Optional game data                |
| `@snapshots` | `/.snapshots`             | Snapper snapshots                 |
| `@efibck`    | `/.efibackup`             | EFI partition backups (automated) |
| `@swap`      | `/.swap`                  | Encrypted swapfile (e.g. 4GB)     |

---

🧠 **Why this layout?**

This architecture is designed to provide:

- 🔒 **Security** through isolated mount points and dedicated mount options.
- 🛟 **Recovery** by keeping the system root in `@`, allowing consistent BTRFS snapshots and system rollback.
- 🛠️ **Maintainability** by separating system data from logs, caches, temporary files and application data.
- 💾 **Efficient snapshots** by excluding frequently changing or non-system data from the `@` snapshot scope.
- 🚀 **Performance** by keeping write-intensive and large data workloads (logs, cache, VMs, games) outside system snapshots.
- 🧩 **Flexibility** by allowing independent subvolumes to be managed, backed up or restored separately without affecting the system root.

---

### 🖼️ Layout Diagram

```
Disk: /dev/nvme0n1 (GPT)
┌──────────────────────────────────────────────────┐
│ Partition Table                                  │
│──────────────────────────────────────────────────│
│ /dev/nvme0n1p1   → EFI System (FAT32, 1GB)       │
│                  └── Mounted at /efi             │
│                                                  │
│ /dev/nvme0n1p2   → LUKS2 Encrypted Volume (~2TB) │
│                  └── mapper/cryptarch            │
│                      └── BTRFS filesystem        │
│                          └── Subvolumes          │
└──────────────────────────────────────────────────┘
```

BTRFS Subvolumes (inside /dev/mapper/cryptarch):

```
┌────────────────────────────────────────────────────────────────────────┐
│ @           → /                                      ← Root filesystem │
│ @home       → /home                                                    │
│ @cache      → /var/cache                                               │
│ @log        → /var/log                                                 │
│ @tmp        → /var/tmp                                                 │
│ @srv        → /srv            ← Kept outside the system snapshot scope |
│ @virt       → /var/lib/libvirt/images                                  │
│ @games      → /opt/games                                               │
│ @snapshots  → /.snapshots                                ← For Snapper │
│ @efibck     → /.efibackup                                ← EFI backups │
│ @swap       → /.swap  ← Dedicated subvolume for the encrypted swapfile │
└────────────────────────────────────────────────────────────────────────┘
```

Boot process:

```
[ EFI Firmware ]
    ↓
[ UKI Image (.efi) in /efi ]
    ↓
[ systemd (init) in initramfs ]
    ↓
[ Unlock LUKS via TPM2 ]
    ↓
[ Mount BTRFS subvolumes ]
    ↓
[ Boot into secure, modern Arch Aegis 🔐🛡️ ]
```

---

## 🔧 Mount Options Summary

### 📂 Mount Points and Options

| 📍 Mount Point | 💽 Device | 🗂️ Subvolumes | ⚙️ Mount Options |
|---|---|---|---|
| `/` | `/dev/mapper/cryptarch` | `@` | `rw,noatime,compress=zstd:3,ssd,discard=async,commit=120` |
| `/efi` | `/dev/nvme0n1p1` | *(N/A)* | `rw,noatime,nodev,nosuid,noexec,fmask=0177,dmask=0077` |
| `/.swap` | `/dev/mapper/cryptarch` | `@swap` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/.snapshots` | `/dev/mapper/cryptarch` | `@snapshots` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/.efibackup` | `/dev/mapper/cryptarch` | `@efibck` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/var/log` | `/dev/mapper/cryptarch` | `@log` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/var/tmp` | `/dev/mapper/cryptarch` | `@tmp` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/var/cache` | `/dev/mapper/cryptarch` | `@cache` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/var/lib/libvirt/images` | `/dev/mapper/cryptarch` | `@virt` | `rw,noatime,nodev,nosuid,noexec,ssd,discard=async,commit=120` |
| `/home` | `/dev/mapper/cryptarch` | `@home` | `rw,noatime,nodev,nosuid,compress=zstd:3,ssd,discard=async,commit=120` |
| `/srv` | `/dev/mapper/cryptarch` | `@srv` | `rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120` |
| `/opt/games` | `/dev/mapper/cryptarch` | `@games` | `rw,noatime,nodev,nosuid,compress=zstd:3,ssd,discard=async,commit=120` |

---

### 📖 Mount Options Explanation

| ⚙️ Option | 🔎 Description | 🏷️ Category |
|---|---|---|
| `rw` | Mount as read-write. | 🔧 Default |
| `noatime` | Do not update file access times, reducing unnecessary filesystem I/O and SSD writes. | 🚀 Performance |
| `nodev` | Prevent character/block device files from being interpreted (security hardening). | 🔒 Security |
| `nosuid` | Disable set-user-ID and set-group-ID bits (security hardening). | 🔒 Security |
| `noexec` | Prevent execution of binaries on this mount (security hardening). | 🔒 Security |
| `fmask=0177` | File mask for default file permissions on FAT32 (600 for files). | 🔒 Security |
| `dmask=0077` | Directory mask for default directory permissions on FAT32 (700 for directories). | 🔒 Security |
| `compress=zstd:3` | Use Zstandard compression at level 3, providing a good balance between compression ratio, CPU usage and performance. | 💾 Performance/Storage |
| `ssd` | Enable BTRFS SSD-specific behavior for SSD/NVMe storage. | 🚀 Performance |
| `discard=async` | Process TRIM/discard operations asynchronously, reducing the performance impact of synchronous discard operations. | 💾 Performance |
| `commit=120` | Set the maximum periodic BTRFS transaction commit interval to 120 seconds, allowing more filesystem changes to be grouped into fewer transaction commits. This can reduce commit-related I/O, metadata activity and unnecessary flash writes. | 💾 Performance/Endurance |
| `subvol=@...` | Mount a specific BTRFS subvolume. | 📂 BTRFS Feature |

> 💡 **Default options:** `noatime` already implies `nodiratime`, so specifying both is redundant. In addition, `space_cache=v2` is the default BTRFS space cache implementation on modern kernels and does not need to be explicitly specified in the mount options.
>
> ⚠️ About `commit=120`: BTRFS normally uses a shorter periodic transaction commit interval. Setting commit=120 increases the maximum interval to 120 seconds, allowing more filesystem changes to be grouped into fewer transaction commits. This can reduce commit-related I/O and metadata activity and may help reduce write amplification and unnecessary flash writes on SSD/NVMe storage. As a result, it may provide a small benefit to storage endurance while also reducing filesystem I/O overhead.
>
> However, `commit=120` does not mean that all filesystem writes remain only in memory for 120 seconds. Applications can explicitly request that data be synchronized to persistent storage using mechanisms such as fsync() or fdatasync(), and BTRFS may also persist data or commit transactions earlier when required. BTRFS can additionally use its tree-log mechanism to make certain fsync() operations durable without requiring a full transaction commit.
>
> The trade-off is therefore a potentially larger window for some recent unsynchronized changes to be lost in the event of a sudden power failure or system crash. Data that has already been explicitly synchronized may still be safely persisted even if the current BTRFS transaction has not yet reached its periodic commit interval.
>
> This setting does not disable BTRFS copy-on-write or its filesystem consistency mechanisms. It changes the maximum periodic transaction commit interval rather than simply delaying every disk write for 120 seconds.
>
> 💡 **Virtual machine storage:** `compress=zstd:3` is intentionally omitted from the `@virt` mount command because `/var/lib/libvirt/images` is configured with the `NOCOW` attribute using `chattr +C`. NOCOW data is not compressed by BTRFS, making the compression option irrelevant for virtual machine disk images.
>
> The BTRFS `nodatacow` mount option is not used for `@virt` because mount options such as `nodatacow` apply at the filesystem level and cannot be independently configured per subvolume when multiple subvolumes belong to the same BTRFS filesystem. Using `chattr +C` therefore allows NOCOW behavior to be applied specifically to `/var/lib/libvirt/images` while preserving normal Copy-on-Write and compression for the rest of the filesystem.

---

### 🔎 Why these mount options?

These options are carefully chosen for:

- 🚀 **Performance**: optimize SSD/NVMe usage and reduce unnecessary filesystem I/O with `noatime`, `ssd`, `discard=async` and a longer `commit=120` transaction interval.
- 🗜️ **Compression**: use transparent **Zstandard compression** with `compress=zstd:3` to reduce disk usage and I/O while maintaining low CPU overhead.
- 🔒 **Security**: apply `nodev`, `nosuid` and `noexec` only where they make sense, according to the purpose of each subvolume.
- 🛡️ **Reliability**: rely on BTRFS copy-on-write and filesystem consistency mechanisms while using asynchronous discard and controlled transaction commits.
- 📸 **Snapshot efficiency**: isolate frequently changing or non-system data such as logs, cache, temporary files, VM images and game libraries from the `@` root subvolume.
- 🔄 **System recovery**: keep the complete system state inside `@`, allowing `snapper` to create consistent system snapshots and restore the system after failed updates.
- 🎮 **Game preservation**: isolate `/opt/games` in its own BTRFS subvolume, allowing Steam and standalone game libraries to be preserved and reused independently of the operating system during a reinstall.
- 💾 **Flexible data management**: dedicated BTRFS subvolumes allow independent snapshots, backups, restores and mount options without affecting the system root.

---

### ✅ Quick Summary

| 🎯 Aspect | ⚙️ Strategy |
|---|---|
| SSD/NVMe optimization | `ssd`, `discard=async` |
| Reduce unnecessary writes | `noatime`, `commit=120` |
| Compression | `compress=zstd:3` |
| Security hardening | `nosuid`, `nodev`, `noexec` where appropriate |
| Transaction commit interval | `commit=120` |
| Filesystem management | BTRFS subvolumes |
| Snapshot management | `@` root subvolume managed by `snapper` |
| System rollback | BTRFS snapshots of `@` |
| Data isolation | `@home`, `@log`, `@cache`, `@tmp`, `@srv`, `@virt`, `@games` |
| VM preservation | Dedicated `@virt` subvolume |
| Game preservation | Dedicated `@games` subvolume |
| Swap isolation | Dedicated `@swap` subvolume |
| EFI backup preservation | Dedicated `@efibck` subvolume |

---

**✅ READY FOR DAILY USE 🖥️**

---

## 📖 Manual Installation (Step-by-step)

> 🧠 For advanced users or educational purposes.

> ⚠️ **Secure Boot must be set to "Setup Mode" in the BIOS/UEFI before installation.**  
> This is required to enroll your own Secure Boot keys with `sbctl`.

This section provides every command used to build the system from a blank disk, explaining each step of the installation process.

The guide covers:

- 🧱 **GPT partitioning and BTRFS filesystem creation**
- 🔐 **LUKS2 encryption with TPM2 auto-unlocking and passphrase fallback**
- 🗂️ **BTRFS subvolume creation and mounting**
- 📸 **Snapper configuration for system snapshots and rollback**
- 📦 **Base system installation**
- 🧰 **System configuration inside the chroot environment**
- 🧬 **Unified Kernel Image (UKI) generation with `mkinitcpio` and `ukify`, signed PCR policies and Secure Boot signing**
- ⚙️ **EFI configuration and direct boot entry creation**
- 🧵 **zRAM configuration**
- 🌀 **Encrypted BTRFS swap file configuration**
- 🛡️ **Post-install hardening and system optimization**
- 🛟 **Fallback UKI configuration for boot recovery**
- 🗄️ **Automatic EFI partition backup and recovery setup**

### 🧱 Step 1 — Pre-Installation Setup

- ⌨️ (Optional) Set keyboard layout to French

```bash
loadkeys fr
```

- 🧼 Clean existing EFI entries if needed (replace X with the entry number)

```bash
efibootmgr
efibootmgr -b X -B
```

- 🔐 Update GPG keys from live environment (recommended before installing)

```bash
pacman -Sy archlinux-keyring
```

### 💽 Step 2 — Disk Partitioning (GPT)

- ⚙️ Partition the disk: EFI (500MB) + LUKS root (rest of disk)

```bash
sgdisk --clear --align-end \
  --new=1:0:+1G --typecode=1:ef00 --change-name=1:"EFI system partition" \
  --new=2:0:0 --typecode=2:8309 --change-name=2:"Linux LUKS" \
  /dev/nvme0n1
```

### 🧼 Step 3 — Main Filesystem Creation

- 🧴 Format EFI partition (optimized for NVMe 4K sector size)

```bash
mkfs.vfat -F 32 -n "SYSTEM" -S 4096 -s 1 /dev/nvme0n1p1
```

- 🔐 Create LUKS2 encrypted container with strong encryption options

```bash
cryptsetup --type luks2 --cipher aes-xts-plain64 --hash sha512 \
  --iter-time 5000 --key-size 512 --pbkdf argon2id \
  --label "Linux LUKS" --sector-size 4096 --use-urandom \
  --verify-passphrase luksFormat /dev/nvme0n1p2
```

- 🔓 Open the LUKS container as /dev/mapper/cryptarch

```bash
cryptsetup --allow-discards --persistent open --type luks2 /dev/nvme0n1p2 cryptarch
```

- 🧊 Format the unlocked LUKS volume with BTRFS (4K sectors)

```bash
mkfs.btrfs -L "Arch Linux" -s 4096 /dev/mapper/cryptarch
```

### 🌳 Step 4 — BTRFS Subvolume Layout

- 🪵 Mount the root BTRFS volume temporarily

```bash
mount -o rw,noatime,compress=zstd:3,ssd,discard=async,commit=120 /dev/mapper/cryptarch /mnt
```

- 📂 Create BTRFS subvolumes

```bash
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@swap
btrfs subvolume create /mnt/@snapshots
btrfs subvolume create /mnt/@efibck
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@tmp
btrfs subvolume create /mnt/@virt
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@srv
btrfs subvolume create /mnt/@games
```

- 🔓 Unmount the volume before remounting subvolumes individually

```bash
umount /mnt
```

### 🛠️ Step 5 — Mount Subvolumes & Prepare System

- 🔧 Mount root subvolume

```bash
mount -o rw,noatime,compress=zstd:3,ssd,discard=async,commit=120,subvol=@ /dev/mapper/cryptarch /mnt
```

- 🗂️ Create necessary mount points

```bash
mkdir -p /mnt/{efi,.swap,.snapshots,.efibackup,var/{log,tmp,cache,lib/libvirt/images},home,srv,opt/games}
```

- 🖥️ Mount EFI system partition with hardened mount options

```bash
mount -o rw,noatime,nodev,nosuid,noexec,fmask=0177,dmask=0077 /dev/nvme0n1p1 /mnt/efi
```

- 🧷 Mount other BTRFS subvolumes

```bash
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@swap /dev/mapper/cryptarch /mnt/.swap
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@snapshots /dev/mapper/cryptarch /mnt/.snapshots
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@efibck /dev/mapper/cryptarch /mnt/.efibackup
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@log /dev/mapper/cryptarch /mnt/var/log
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@tmp /dev/mapper/cryptarch /mnt/var/tmp
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@cache /dev/mapper/cryptarch /mnt/var/cache
mount -o rw,noatime,nodev,nosuid,noexec,ssd,discard=async,commit=120,subvol=@virt /dev/mapper/cryptarch /mnt/var/lib/libvirt/images
mount -o rw,noatime,nodev,nosuid,compress=zstd:3,ssd,discard=async,commit=120,subvol=@home /dev/mapper/cryptarch /mnt/home
mount -o rw,noatime,nodev,nosuid,noexec,compress=zstd:3,ssd,discard=async,commit=120,subvol=@srv /dev/mapper/cryptarch /mnt/srv
mount -o rw,noatime,nodev,nosuid,compress=zstd:3,ssd,discard=async,commit=120,subvol=@games /dev/mapper/cryptarch /mnt/opt/games
```

- 💾 Disable Copy-on-Write for virtual machine disk images

```bash
chattr +C /mnt/var/lib/libvirt/images
```

> 💡 **BTRFS NOCOW for virtual machine images**
>
> Virtual machine disk images such as `qcow2` files are frequently modified through small and random writes. When stored on BTRFS with Copy-on-Write enabled, these workloads can gradually increase file fragmentation and introduce additional CoW overhead.
>
> The `@virt` subvolume is therefore dedicated to virtual machine disk images and its root directory is marked with the BTRFS `NOCOW` attribute using `chattr +C`.
>
> The attribute is persistent and only needs to be configured once. New files created inside `/var/lib/libvirt/images` inherit the `NOCOW` behavior, allowing their data to be updated in place instead of using BTRFS Copy-on-Write.
>
> ⚠️ `NOCOW` also disables BTRFS data checksumming and compression for the affected file data. For this reason, it is intentionally limited to the virtual machine image directory and is not applied globally to the filesystem.
>
> The `+C` attribute must be applied **after mounting `@virt`**. Applying it to the mount point before mounting the subvolume would modify the underlying directory instead of the root directory of the `@virt` subvolume.

### 💾 Step 6 — Create Swap File

- 🛏️ Create 4GB swap file on BTRFS subvolume

```bash
btrfs filesystem mkswapfile --size 4g /mnt/.swap/swapfile
chmod 600 /mnt/.swap/swapfile
```

> 🔐 **Note:** The swap file is **not enabled at this stage**.
>
> Arch Aegis uses an **ephemeral encrypted swap** configured through **`/etc/crypttab`**, using a random key generated from **`/dev/urandom`** at every boot.
>
> The encrypted swap mapping and the `swapon` command will therefore be configured later in the installation guide, once the encrypted swap device has been properly configured.

### 📦 Step 7 — Install Base System

- 🧱 Install base packages, kernel, firmware, EFI tools, Btrfs support, text editor, Secure Boot tools, UKI assembler, splash screen and zRAM generator service.

**🔹 Standard installation (Recommended)**

For a general-purpose Arch Linux installation, use the `linux-firmware` meta-package to install the available firmware collections.

```bash
pacstrap /mnt base base-devel linux linux-headers linux-firmware amd-ucode neovim efibootmgr btrfs-progs sbctl systemd-ukify plymouth zram-generator
```

> 💡 `linux-firmware` is a meta-package that installs the official firmware collections for different hardware vendors. This is the recommended approach when hardware-specific firmware requirements have not been identified.
>
> ⚠️ `amd-ucode` provides CPU microcode updates for AMD processors. Replace it with `intel-ucode` on Intel systems.

**🔹 Minimal firmware installation (Advanced / Hardware-specific)**

For a more minimal installation, replace the `linux-firmware` meta-package with only the firmware packages required by your hardware.

For example, on my AMD Ryzen system with an AMD Radeon RX 5700 XT:

```bash
pacstrap /mnt base base-devel linux linux-headers linux-firmware-amd linux-firmware-amdgpu linux-firmware-realtek amd-ucode neovim efibootmgr btrfs-progs sbctl systemd-ukify plymouth zram-generator
```

Firmware packages used in this configuration:

- `linux-firmware-amd` — Firmware for supported AMD platform components.
- `linux-firmware-amdgpu` — Firmware for AMD Radeon GPUs.
- `linux-firmware-realtek` —  Firmware for Realtek devices, including Ethernet, Wi-Fi and Bluetooth controllers. Required in this configuration for the RTL8761BU Bluetooth adapter.
- `linux-firmware-whence` — Firmware provenance, licensing and redistribution information (installed automatically as a dependency).

> ⚠️ This minimal configuration is hardware-specific. Other devices, including Wi-Fi and Bluetooth adapters, may require additional firmware packages.
>
> All firmware packages used in this configuration are provided by the official Arch Linux repositories. No third-party or AUR firmware packages are required.
>
> 💡 Firmware requirements can be investigated using kernel logs and firmware-loading diagnostics. A loaded kernel module does not necessarily mean its associated firmware package is required.

**📡 Optional — Wireless Regulatory Database (Wi-Fi)**

If your system uses Wi-Fi, installing the wireless regulatory database is recommended:

```bash
pacstrap /mnt wireless-regdb
```

The `wireless-regdb` package provides `regulatory.db`, used by the Linux kernel's `cfg80211` wireless configuration subsystem.

It defines regulatory restrictions for wireless communication, including:

- Allowed Wi-Fi frequency bands and channels.
- Maximum permitted transmission power.
- Country-specific wireless regulations.
- Restrictions such as DFS requirements on certain channels.

> 💡 `wireless-regdb` is not a Wi-Fi device firmware package. It provides regulatory information, while the actual Wi-Fi firmware depends on the wireless chipset.
>
> On Ethernet-only systems without Wi-Fi requirements, this package can generally be omitted.
>
> ⚠️ Do not blacklist `cfg80211` on systems requiring Wi-Fi.

**📝 Additional notes**

- `base-devel` is required for building packages from the AUR or compiling software from source.
- `linux-headers` is required when building external kernel modules, particularly through DKMS.
- CPU microcode packages (`amd-ucode` / `intel-ucode`) are separate from hardware firmware collections.
- The minimal firmware approach is intended for advanced users who have verified their hardware requirements.

> 💡 `base-devel` is required for building packages from the AUR or compiling software from source, and `linux-headers` is needed for DKMS to build and maintain kernel modules.

### 🗂️ Step 8 — Generate fstab

- 📄 Generate `fstab` with UUIDs

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

- 🔍 Review the generated `fstab` and verify the filesystem check values

```bash
cat /mnt/etc/fstab
```

- Ensure that all **BTRFS** filesystems use `0 0`, while the **EFI System Partition (FAT32)** uses `0 2`:

```bash
UUID=<BTRFS-UUID-PARTITION>      /       btrfs      rw,noatime,compress=zstd:3,ssd,discard=async,commit=120,subvol=/@      0 0
UUID=<EFI-UUID-PARTITION>        /efi    vfat       rw,noatime,nodev,nosuid,noexec,fmask=0177,dmask=0077                   0 2
```

> 💡 **Why `0 0` for BTRFS and `0 2` for the EFI System Partition?**
>
> BTRFS does not require the traditional boot-time filesystem check workflow used by filesystems such as Ext4 or FAT. According to the `fsck.btrfs` documentation, the `fs_passno` field should therefore be set to `0` for BTRFS filesystems.
>
> The EFI System Partition, however, uses **FAT32/VFAT** and can be checked with `fsck.fat`. Setting its `fs_passno` value to `2` allows the system to perform the appropriate filesystem check when required.
>
> Since `/efi` is not the root filesystem, it uses `2` rather than `1`. The value `1` is traditionally reserved for a root filesystem that requires an `fsck` check before other filesystems.

> 📝 **`fstab` uses the last two fields to control `dump` and filesystem checks:**
>
> | Value | 🔎 Description |
> |-------|----------------|
> | `0 0` | 🚫 Disable `dump` and do not schedule an automatic filesystem check through the traditional `fsck` workflow. Used for BTRFS filesystems in Arch Aegis. |
> | `0 1` | 💾 Disable `dump` and give the filesystem the highest check priority. Traditionally used for a root filesystem requiring `fsck`. |
> | `0 2` | 💾 Disable `dump` and check the filesystem after filesystems with priority `1`. Used here for the FAT32 EFI System Partition. |

> 🔐 The `UUID=<...>` values above are placeholders. `genfstab` will automatically generate the correct UUID entries for the mounted filesystems.
>
> Review the generated file before continuing and ensure that **all BTRFS entries end with `0 0`** and that the **FAT32 EFI System Partition ends with `0 2`**.

### 🚪 Step 9 — Enter Chroot

- 🌀 Change root into new system

```bash
arch-chroot /mnt
```

### 🌐 Step 10 — Keyboard & Locale Configuration

- ⌨️ Set virtual console keyboard to French

```bash
nvim /etc/vconsole.conf
```

- Content:

```bash
KEYMAP=fr
FONT=lat9w-16
```

- 🧩 Configure the system-wide X11 keyboard layout

```bash
mkdir -p /etc/X11/xorg.conf.d
nvim /etc/X11/xorg.conf.d/00-keyboard.conf
```

- Content:

```bash
Section "InputClass"
    Identifier "system-keyboard"
    MatchIsKeyboard "on"
    Option "XkbLayout" "fr"
    Option "XkbModel" "pc105"
    Option "XkbVariant" "azerty"
    Option "XkbOptions" "compose:rctrl"
EndSection
```

> 💡 The keyboard configuration is written directly to disk because `localectl set-x11-keymap fr pc105 azerty compose:rctrl` relies on D-Bus and `systemd-localed`, which may not be available inside the chroot environment.
>
> This provides a persistent system-wide XKB configuration for Xorg and compatible Wayland display managers, including Plasma Login Manager.
>
> After the first boot, the configuration can be verified using `localectl status`.

> 💡 This ensures correct keyboard compatibility with Xorg/XWayland apps and proper layout support in display managers like Plasma Login Manager (used by KDE Plasma).

- 🌍 Set system-wide locale

```bash
nvim /etc/locale.conf
```

- Content:

```bash
LANG=fr_FR.UTF-8
LC_COLLATE=C
```

- 🔓 Enable required locales

```bash
nvim /etc/locale.gen
```

- Uncomment:

```bash
fr_FR.UTF-8 UTF-8
```

- ⚙️ Generate locale definitions

```bash
locale-gen
```

### 🔢 Step 11 — TTY Behavior (Enable NumLock)

- 🧷 Create drop-in to activate NumLock automatically on TTY login

```bash
mkdir /etc/systemd/system/getty@.service.d
nvim /etc/systemd/system/getty@.service.d/activate-numlock.conf
```

- Content:

```bash
[Service]
ExecStartPre=/bin/sh -c 'setleds -D +num < /dev/%I'
```

> 💡 This enables NumLock automatically when a getty session starts on a virtual terminal (TTY).

### 🖥️ Step 12 — Host Identity Configuration

- 🏷️ Set system hostname

```bash
nvim /etc/hostname
```

- Content:

```bash
lianli-arch
```

- 🧭 Set hosts file entries for local networking

```bash
nvim /etc/hosts
```

- Content:

```bash
127.0.0.1      localhost
::1            localhost
127.0.1.1      lianli-arch.zenitram lianli-arch
192.168.1.101  lianli-arch.zenitram lianli-arch
```

> 💡 **Note:** The hostname, domain name and local IP address shown above are examples based on the Arch Aegis reference installation.
>
> These values should be adapted to your own system and network environment:
>
> - `lianli-arch` → replace with your preferred **hostname**.
> - `zenitram` → replace with your own **local domain name**, if you use one.
> - `192.168.1.101` → replace with the **static or reserved IP address** assigned to your machine on your local network.
>
> The `localhost` entries (`127.0.0.1` and `::1`) should remain unchanged.
>
> 💻 **For laptops or mobile systems:** avoid hardcoding a local domain name or LAN IP address in `/etc/hosts` if the machine is expected to connect to different networks. The IP address and local network domain may change depending on the DHCP/DNS configuration of each network.
>
> In this case, a minimal and portable configuration is recommended:
>
> ```bash
> 127.0.0.1      localhost
> ::1            localhost
> 127.0.1.1      laptop
> ```
>
> The hostname remains part of the machine's identity, while network-specific parameters such as the **LAN IP address and local domain name** can be provided dynamically by the current network configuration.
>
> 🖥️ **For desktops or servers on a controlled network:** a local domain name and a static or DHCP-reserved IP address can be explicitly defined, as shown in the Arch Aegis reference configuration.

### 🕒 Step 13 — Timezone & Clock Setup

- 🌍 Set system timezone

```bash
ln -sf /usr/share/zoneinfo/Europe/Paris /etc/localtime
```

- ⏱️ Sync hardware clock with system time

```bash
hwclock --systohc
```

> 💡 This synchronizes the hardware clock with the configured system time.

### 🧠 Step 14 — Initramfs Configuration

- ⚙️ Configure `mkinitcpio` to use the systemd-based initramfs and required early-boot components

```bash
nvim /etc/mkinitcpio.conf
```

- Content:

```bash
MODULES=(amdgpu)

HOOKS=(systemd plymouth autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt filesystems sd-shutdown)
```

> 💡 **Why is the `fsck` hook not included?**
>
> Arch Aegis intentionally relies on the **systemd-based filesystem check mechanism** rather than the `mkinitcpio` `fsck` hook.
>
> There are two possible filesystem check mechanisms during the boot process:
>
> 1. The `mkinitcpio` `fsck` hook can check the root filesystem directly from the initramfs before mounting it.
> 2. Systemd can perform filesystem checks according to the `fs_passno` values defined in `/etc/fstab`.
>
> Arch Aegis uses the second approach. The `fsck` hook is therefore omitted from `mkinitcpio.conf`, and the root filesystem is initially mounted read-only using the `ro` kernel parameter. Systemd can then handle filesystem checks according to the configuration defined in `/etc/fstab`.
>
> The root filesystem uses **BTRFS**, which does not require the traditional boot-time `fsck` workflow. According to the `fsck.btrfs` documentation, BTRFS filesystems should use an `fs_passno` value of `0`. BTRFS provides its own integrity mechanisms and dedicated maintenance and diagnostic tools such as `btrfs scrub` and `btrfs check`.
>
> The **FAT32 EFI System Partition (`/efi`)**, however, uses an `fs_passno` value of `2`, allowing systemd to check it with the appropriate FAT filesystem checker during the normal boot process.
>
> The resulting filesystem check strategy is therefore:
>
> - **BTRFS filesystems → `0 0`** — excluded from the traditional `fsck` workflow.
> - **FAT32 EFI System Partition → `0 2`** — checked by systemd when required.
> - **No `fsck` mkinitcpio hook** — filesystem checks are handled through the systemd-based mechanism.
> - **`ro` kernel parameter** — the root filesystem is initially mounted read-only as required by this workflow.
>
> ⚠️ The kernel parameter `fsck.mode=skip` is intentionally **not used**, as it would disable filesystem checks entirely. This would also prevent the FAT32 EFI System Partition from being checked through the systemd-based mechanism.
>
> This keeps the initramfs focused on the components actually required for early boot while applying the appropriate filesystem check strategy to each filesystem type.

- 🔐 Configure the encrypted root volume for early userspace

```bash
nvim /etc/crypttab
```

- Content:

```text
cryptarch UUID=<NVME-UUID> none x-initrd.attach,tpm2-device=auto,password-echo=no,x-systemd.device-timeout=0,timeout=0,no-read-workqueue,no-write-workqueue,discard
```

- Get `<NVME-UUID>` directly from Neovim:

```bash
:read ! lsblk -dno UUID /dev/nvme0n1p2
```

> ⚠️ **`/etc/crypttab.initramfs` is deprecated**
>
> Older `mkinitcpio` configurations used `/etc/crypttab.initramfs` to define encrypted devices that had to be unlocked during early userspace.
>
> This file is now deprecated. The encrypted root device should instead be defined in the standard `/etc/crypttab` file and marked with the `x-initrd.attach` option.
>
> `x-initrd.attach` identifies the entry as required during the initramfs stage, allowing the `sd-encrypt` hook and systemd-based initramfs to handle the encrypted root volume during early boot.
>
> This also allows both early-userspace and regular userspace encrypted devices to be described in the same `/etc/crypttab` configuration, with `x-initrd.attach` distinguishing devices that must be available from the initramfs.

> 💡 **`crypttab` options explained**
>
> The entry follows the standard `crypttab` format:
>
> ```text
> <name>    <encrypted-device>    <key-file>    <options>
> ```
>
> - `cryptarch` — Creates the decrypted device mapping as `/dev/mapper/cryptarch`.
> - `UUID=<NVME-UUID>` — Identifies the LUKS2 partition by UUID instead of relying on a potentially variable device name such as `/dev/nvme0n1p2`.
> - `none` — No external key file is specified. The volume can be unlocked through the enrolled TPM2 token or, when necessary, with the LUKS recovery passphrase.
> - `x-initrd.attach` — Marks the encrypted root device for setup during the initramfs stage and keeps the mapping attached until the root filesystem has been unmounted during shutdown.
> - `tpm2-device=auto` — Automatically discovers the TPM2 device and attempts to unlock the LUKS2 volume using the enrolled TPM2 token.
> - `password-echo=no` — Prevents the LUKS passphrase from being displayed while it is entered manually.
> - `x-systemd.device-timeout=0` — Allows systemd to wait indefinitely for the encrypted device to become available.
> - `timeout=0` — Disables the unlock timeout, allowing manual passphrase entry to remain available without a time limit if automatic TPM2 unlocking fails.
> - `no-read-workqueue` — Disables the dm-crypt read workqueue, reducing additional I/O scheduling overhead on fast storage such as NVMe devices.
> - `no-write-workqueue` — Disables the dm-crypt write workqueue for the same reason.
> - `discard` — Allows discard/TRIM requests to pass through the dm-crypt layer to the underlying SSD/NVMe device.
>
> 🔐 TPM2 provides convenient automatic unlocking but does not replace the LUKS recovery passphrase. If TPM2 automatic unlocking fails, the passphrase remains available as an independent recovery method.
>
> 💾 Allowing `discard` through dm-crypt is required for filesystem discard/TRIM requests to reach the underlying SSD.
>
> ⚡ `no-read-workqueue` and `no-write-workqueue` are performance-oriented dm-crypt options intended to reduce workqueue overhead on fast storage. They are optimizations rather than requirements for LUKS2 or TPM2 operation.
>
> 💡 Only encrypted devices required during **early userspace** need `x-initrd.attach`. Encrypted devices intended to be activated later by the running system can remain in `/etc/crypttab` without this option.

### 🧵 Step 15 — Kernel Command Line Configuration

- 📁 Create the kernel command line configuration directory

```bash
mkdir /etc/cmdline.d
```

- ⚙️ Configure root filesystem and boot logging options

```bash
nvim /etc/cmdline.d/01-root.conf
```

- Content:

```text
root=/dev/mapper/cryptarch rootfstype=btrfs rootflags=subvol=@ ro loglevel=3 quiet splash
```

> 💡 **Why `ro`?**
>
> The `ro` kernel parameter initially mounts the root filesystem read-only during early boot.
>
> Systemd can then process filesystem checks according to the `fs_passno` values defined in `/etc/fstab` before the corresponding filesystems are mounted or remounted read-write.
>
> In Arch Aegis, BTRFS filesystems use `fs_passno=0` and are therefore excluded from the traditional `fsck` workflow, while the FAT32 EFI System Partition uses `fs_passno=2` and can be checked by systemd.
>
> The root filesystem is subsequently remounted read-write according to its `/etc/fstab` mount options.

> 💡 **Boot splash screen**
>
> The `splash` kernel parameter enables the graphical boot splash screen provided by Plymouth.
>
> If you prefer to use only the static splash screen embedded in the Unified Kernel Image (UKI) through the `mkinitcpio` preset configured in the following step, you can omit the `splash` kernel parameter.
>
> Both mechanisms are independent and can coexist, but using only one avoids redundant boot splash screens.

- 🧠 Disable kernel zswap to avoid duplicate swap compression when using zRAM as the primary swap device

```bash
nvim /etc/cmdline.d/02-no-zswap.conf
```

- Content:

```text
zswap.enabled=0
```

- 🔐 Configure kernel security

```bash
nvim /etc/cmdline.d/03-security.conf
```

- Content:

```text
lockdown=integrity module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1
```

> 💡 **Kernel security and hardening**
>
> **`lockdown=integrity`**
>
> Linux Kernel Lockdown provides three security modes:
>
> - `none`: No lockdown restrictions.
> - `integrity`: Prevents certain operations that could compromise kernel integrity, even when performed by root.
> - `confidentiality`: Extends integrity protection by restricting access to sensitive kernel information.
>
> The `integrity` mode provides an additional security layer, particularly when combined with Secure Boot.
>
> **`module.sig_enforce=1`**
>
> Enforces kernel module signature verification. Only modules signed with a trusted key can be loaded into the kernel.
>
> This prevents unsigned or untrusted kernel modules from being loaded, even by privileged users.
>
> **`sysctl.kernel.kexec_load_disabled=1`**
>
> Disables the `kexec_load` and `kexec_file_load` system calls, preventing the loading of another kernel directly from the running system.
>
> Once enabled, this restriction cannot be reverted until the next reboot.
>
> Together, these parameters strengthen kernel integrity and complement the Secure Boot chain of trust.
>
> ⚠️ These security settings may restrict unsigned third-party kernel modules, DKMS modules, low-level debugging tools, hibernation and kexec-based crash recovery.
>
> Additional kernel security parameters may be added to this file later, after evaluating their compatibility and potential performance impact.

### 🧬 Step 16 — Initramfs Preset for Unified Kernel Image (UKI)

- 🔧 Setup mkinitcpio preset to generate a UKI

```bash
nvim /etc/mkinitcpio.d/linux.preset
```

- Content only:

```bash
ALL_kver="/boot/vmlinuz-linux"

PRESETS=('default' 'fallback')

default_uki="/efi/EFI/Linux/arch-linux.efi"

fallback_uki="/efi/EFI/Linux/arch-linux-fallback.efi"
fallback_options="-S autodetect"
```

> 💡 `default_options="--splash=/usr/share/systemd/bootctl/splash-arch.bmp"` is commented out by default and can be uncommented to enable the splash screen, but it may be redundant if **Plymouth** is used.

### 🔏 Step 17 — UKI PCR Signing with ukify

- 🔑 Generate the PCR signing key pair

```bash
ukify genkey --pcr-private-key=/etc/systemd/tpm2-pcr-private-key-initrd.pem --pcr-public-key=/etc/systemd/tpm2-pcr-public-key-initrd.pem
```

- ⚙️ Configure ukify

```bash
nvim /etc/kernel/uki.conf
```

- Content:

```text
[UKI]
PCRPKey=/etc/systemd/tpm2-pcr-public-key-initrd.pem
SignInitrdPCRs=yes

[PCRSignature:initrd]
Phases=enter-initrd
PCRPrivateKey=/etc/systemd/tpm2-pcr-private-key-initrd.pem
PCRPublicKey=/etc/systemd/tpm2-pcr-public-key-initrd.pem
```

> 💡 **How mkinitcpio and ukify work together**
>
> When `ukify` is installed, `mkinitcpio` automatically uses it to assemble Unified Kernel Images.
>
> - `mkinitcpio` generates the initramfs and manages the default and fallback presets.
> - `ukify` assembles the UKIs and generates signed PCR policies using `systemd-measure`.
> - `sbctl` signs the resulting UKIs for UEFI Secure Boot.
>
> The initramfs is generated as a temporary build artifact and embedded directly into the UKI. No standalone `initramfs-linux.img` needs to be retained.
>
> The `.pcrpkey` section contains the public key used to verify PCR policy signatures, while `.pcrsig` contains the generated signatures.
>
> PCR policy signing and Secure Boot signing are separate mechanisms. The PCR signing keys do not replace the Secure Boot keys managed by `sbctl`.

> [!IMPORTANT]
> Keep the PCR private key secure. Never store it on the EFI System Partition...

### 🔐 Step 18 — Secure Boot with sbctl

- 🔑 Create Secure Boot keys

```bash
sbctl create-keys
```

- 📥 Enroll custom keys, firmware keys and micr0$0ft💩 keys

```bash
sbctl enroll-keys -m -f
```

> 💡 **Secure Boot certificate enrollment**
>
> - `-m` (`--microsoft`): Includes Microsoft UEFI certificates
>   to maintain compatibility with Microsoft-signed EFI binaries
>   and hardware Option ROMs.
>
> - `-f` (`--firmware-builtin`): Includes the firmware-provided
>   default KEK and db certificates to maintain compatibility
>   with OEM-specific firmware and hardware.
>
> The custom Platform Key (PK) generated by sbctl remains under
> your control.
>
> This approach provides broader hardware compatibility while
> retaining a custom Secure Boot signing infrastructure.
>
> ⚠️ Omitting Microsoft or OEM certificates may cause firmware
> update failures, hardware initialization issues or, in extreme
> cases, render the device unbootable.

- 🛠️ Generate the Unified Kernel Image

```bash
mkdir -p /efi/EFI/Linux
mkinitcpio -p linux
```

> ℹ️ Note: TPM2-based disk decryption will be configured after the first reboot to ensure the system is fully initialized and all required services are available.

> 💡 **Automatic UKI signing with `sbctl`**
>
> `sbctl` provides a **`mkinitcpio` post-hook** that automatically signs newly generated UKI files with the enrolled Secure Boot key.
>
> Therefore, no manual `sbctl sign` command is required after running `mkinitcpio`.
>
> - 🔍 Verify that the UKI is correctly signed:
>
> ```bash
> sbctl verify
> ```
>
> - Result:
>
> ```bash
> Verifying file database and EFI images in /efi...
> ✓ /efi/EFI/Linux/arch-linux-fallback.efi is signed
> ✓ /efi/EFI/Linux/arch-linux.efi is signed
> ```
>
> - ✍️ If the UKIs are not signed, they can be signed manually and added to the `sbctl` database:
>
> ```bash
> sbctl sign -s /efi/EFI/Linux/arch-linux.efi
> sbctl sign -s /efi/EFI/Linux/arch-linux-fallback.efi
> ```
>
> The `-s` option saves the file path in the `sbctl` database, allowing it to be included in future automatic signing operations.

- 🧹 Clean up unused initramfs images (Optional)

```bash
rm /boot/initramfs-*.img
```

> 💡 When using a Unified Kernel Image (UKI), the standalone `initramfs-*.img` files in `/boot` are no longer used for booting. They may have been generated automatically during the initial system installation with pacstrap.
>
> These leftover images can therefore be safely removed.

### 💻 Step 19 — EFI Boot Entry

- 🧷 Register UKI with UEFI firmware

```bash
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux" --loader /EFI/Linux/arch-linux.efi --unicode
efibootmgr --create --disk /dev/nvme0n1 --part 1 --label "Arch Linux Fallback" --loader /EFI/Linux/arch-linux-fallback.efi --unicode
```

- 🔢 Set UEFI boot order

```bash
efibootmgr -o 0000,0001
```

> 💡 **Boot order note:** The `Boot####` identifiers assigned to the newly created EFI entries may differ depending on the firmware and on existing NVRAM entries.
>
> Use the following command to display the current EFI boot entries and boot order:
>
> ```bash
> efibootmgr -v
> ```
>
> Then replace `0000,0001` with the actual `Boot####` identifiers assigned to the **Arch Linux** and **Arch Linux Fallback** entries, keeping the preferred boot entry first.
>
> For example, if `efibootmgr -v` shows:
>
> ```text
> Boot0003* Arch Linux
> Boot0004* Arch Linux Fallback
> ```
>
> configure the boot order with:
>
> ```bash
> efibootmgr -o 0003,0004
> ```

### 🧠 Step 20 — zRAM Setup

- ⚙️ Configure zRAM swap device (primary in-memory compressed swap)

```bash
nvim /etc/systemd/zram-generator.conf
```

- Content (balanced gaming + desktop performance):

```ini
[zram0]
zram-size = min(ram / 4, 8 * 1024)
compression-algorithm = zstd
swap-priority = 100
fs-type = swap
```

> 💡 **zRAM configuration explained**
>
> **`zram-size = min(ram / 4, 8 * 1024)`**
>
> Sets the logical capacity of the zRAM device to 25% of the
> available physical RAM, with a maximum size of 8 GiB.
>
> | Physical RAM | zRAM capacity |
> | ------------ | ------------- |
> | 4 GiB        | 1 GiB         |
> | 8 GiB        | 2 GiB         |
> | 16 GiB       | 4 GiB         |
> | 32 GiB       | 8 GiB         |
> | 64 GiB       | 8 GiB         |
>
> The configured size represents the logical capacity of the
> uncompressed data stored in zRAM, not a fixed physical RAM
> reservation. Actual memory consumption grows dynamically
> depending on usage, compression efficiency and metadata overhead.
>
> **`compression-algorithm = zstd`**
>
> Uses the Zstandard compression algorithm, providing a good
> balance between compression efficiency, CPU overhead and
> decompression performance.
>
> Compared to faster algorithms such as LZ4, Zstandard generally
> achieves a higher compression ratio at the cost of additional
> CPU processing.
>
> **`swap-priority = 100`**
>
> Assigns a high priority to the zRAM swap device, ensuring
> that it is preferred over the encrypted disk-based swap
> configured in the following step.
>
> **`fs-type = swap`**
>
> Configures the zRAM block device as a swap device rather
> than as a conventional filesystem.
>
> This allows the Linux kernel to store inactive anonymous
> memory pages in compressed RAM instead of immediately
> writing them to physical storage.

- 🧮 Configure kernel virtual memory parameters for zRAM-based swap behavior

```bash
nvim /etc/sysctl.d/99-vm-zram-parameters.conf
```

- Content (low-latency desktop + gaming responsiveness):

```ini
vm.swappiness = 20
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
vm.page-cluster = 0
```

> 💡 **Virtual memory parameters explained**
>
> **`vm.swappiness = 20`**
>
> Controls the relative preference between reclaiming anonymous
> memory through swap and reclaiming filesystem-backed memory.
>
> A value of `20` favors keeping anonymous application memory
> in physical RAM and reclaiming filesystem cache when possible.
>
> This is a conservative swapping policy intended to limit
> compression and decompression overhead during desktop and
> gaming workloads.
>
> The supported range is `0–200`, with a kernel default of `60`.
>
> Higher values may be beneficial for systems using fast
> in-memory swap devices such as zRAM.
>
> Note that swappiness does not represent a percentage of RAM
> usage or a fixed threshold at which swapping begins.
>
> **`vm.watermark_boost_factor = 0`**
>
> Disables temporary memory watermark boosting in response
> to memory fragmentation events.
>
> The kernel default is `15000` (150%).
>
> Disabling this mechanism may reduce additional memory reclaim
> activity caused by fragmentation, but can also reduce the
> availability of contiguous memory blocks for higher-order
> allocations.
>
> **`vm.watermark_scale_factor = 125`**
>
> Controls the distance between memory watermarks used by
> the kernel's background memory reclaim daemon (`kswapd`).
>
> Values are expressed in fractions of 10,000:
>
> - `10` (kernel default): 0.1%
> - `125`: 1.25%
>
> Increasing this value allows background memory reclaim to
> start earlier and maintain a larger free-memory margin.
>
> This may reduce direct reclaim stalls during sudden memory
> allocation bursts, improving responsiveness under memory
> pressure at the cost of potentially increased background
> reclaim activity.
>
> **`vm.page-cluster = 0`**
>
> Controls swap read-ahead using a logarithmic scale.
>
> - `0`: 1 page
> - `1`: 2 pages
> - `2`: 4 pages
> - `3`: 8 pages (kernel default)
>
> Setting this value to `0` disables additional swap
> read-ahead, retrieving only the requested page.
>
> This is particularly suitable for zRAM, where random
> access latency is significantly lower than on conventional
> disk-based swap devices.
>
> It may reduce unnecessary decompression operations and
> memory consumption when accessing swapped-out pages.
>
> Note that this parameter applies globally to all swap
> devices, including the secondary disk-based swap.

> [!NOTE]
> These virtual memory parameters are workload-dependent
> tuning choices rather than universal performance optimizations.
>
> Their effectiveness may vary depending on available RAM,
> CPU performance, application behavior and memory pressure.
>
> zswap is explicitly disabled in Step 15 to avoid introducing
> an additional compressed swap caching layer alongside zRAM.

- 🔍 Verify zRAM configuration after the first boot

```bash
zramctl
swapon --show
```

- Verify the active virtual memory parameters

```bash
sysctl vm.swappiness \
       vm.watermark_boost_factor \
       vm.watermark_scale_factor \
       vm.page-cluster
```

### 🔄 Step 21 — Encrypted Swap Setup

- 🔐 Add encrypted swap mapping using `/dev/urandom` (secure swapfile via device-mapper)

```bash
nvim /etc/crypttab
```

- Content:

```bash
swap      /.swap/swapfile      /dev/urandom      swap,cipher=aes-xts-plain64,sector-size=4096
```

- 📄 Add swap entry with low priority (fallback to zram)

```bash
nvim /etc/fstab
```

- Content:

```bash
#    /.swap/swapfile      ENCRYPTED FALLBACK SWAP
/dev/mapper/swap      none      swap      pri=0      0 0
```

### 📦 Step 22 — Pacman Configuration

- 📦 Enable multilib, candy theme, parallel downloads & ignore snapper cron jobs

```bash
nvim /etc/pacman.conf
```

- Content:

```bash
NoExtract = etc/cron.hourly/snapper
Color
ILoveCandy
ParallelDownloads = 10

[multilib]
Include = /etc/pacman.d/mirrorlist
```

### 🌐 Step 23 — Network Configuration

> 🔀 Choose one network management method depending on your setup
- ⚙️ `systemd-networkd` → lightweight, minimal and server-friendly — configured for wired networking in this guide
- 🖥️ `NetworkManager` → recommended for desktop environments (e.g. KDE Plasma, GNOME) and Wi-Fi

#### ⚙️ Option A — systemd-networkd (Wired Setup — Minimal & Lightweight)

- 📡 Configure wired interface for DHCP, mDNS, and IPv6

```bash
nvim /etc/systemd/network/20-wired.network
```

- Content:

<details>
<summary>📄 <code>20-wired.network</code> content (click to expand)</summary>

```bash
[Match]
Name=eno* ens* enp* eth*

[Link]
RequiredForOnline=routable

[Network]
DHCP=yes
IPv6PrivacyExtensions=yes
MulticastDNS=yes

[DHCPv4]
RouteMetric=100

[IPv6AcceptRA]
RouteMetric=100
```

</details>

####  ⚙️ Option B — NetworkManager (Desktop-Friendly, Wi-Fi Ready)

> 💡 Recommended if you plan to use KDE Plasma, GNOME, or need Wi-Fi support

- 📦 Install NetworkManager

```bash
pacman -S networkmanager
```

### 🔌 Step 24 — Basic Packages: Bluetooth, Snapper, Pacman Cache Service, Reflector, Firewall

- 📦 Install essential tools

```bash
pacman -S bluez snapper pacman-contrib reflector firewalld
```

### 🕰️ Step 25 — Time Sync with French NTP Servers

- ⏲️ Set systemd-timesyncd to use French pool servers

```bash
nvim /etc/systemd/timesyncd.conf
```

- Content:

```bash
[Time]
NTP=0.fr.pool.ntp.org 1.fr.pool.ntp.org 2.fr.pool.ntp.org 3.fr.pool.ntp.org
FallbackNTP=0.arch.pool.ntp.org 1.arch.pool.ntp.org 2.arch.pool.ntp.org 3.arch.pool.ntp.org
```

### 🚀 Step 26 — I/O Scheduler Tuning for NVMe

- 📉 Disable I/O scheduler on NVMe device to use none (for performance)

```bash
nvim /etc/udev/rules.d/60-schedulers.rules
```

- Content:

```bash
# NVMe SSD - No I/O scheduler
ACTION=="add|change", KERNEL=="nvme[0-9]*", ENV{DEVTYPE}=="disk", ATTR{queue/scheduler}="none"
```

### 🌐 Step 27 — Reflector Configuration (Update Mirrorlist)

- 🌍 Optimize pacman mirrors by age, country, and protocol

```bash
nvim /etc/xdg/reflector/reflector.conf
```

- Content:

```bash
--save /etc/pacman.d/mirrorlist
--protocol https
--country France,Germany,Netherlands
--latest 5
--sort age
```

### ⚙️ Step 28 — Enable Key Services (Networking, Bluetooth, Time, Firewall, Maintenance)

- 🌐 Enable network services (based on your previous choice)

- ⚙️ If using *systemd-networkd*:

```bash
systemctl enable systemd-networkd.service
systemctl enable systemd-resolved.service
```

> 💡 `/etc/resolv.conf` will be linked to the `systemd-resolved` stub resolver **after leaving the chroot**, because `/etc/resolv.conf` is bind-mounted from the Arch Linux live environment while inside `arch-chroot` and cannot be replaced reliably from within the chroot.

- 🖥️ If using *NetworkManager*:

```bash
systemctl enable NetworkManager.service
```

- 🔧 Enable essential system services

```bash
systemctl enable bluetooth.service
systemctl enable systemd-timesyncd.service
```

- 🧱 Enable firewall service

```bash
systemctl enable firewalld.service
```

- 🧹 Enable maintenance timers (package cache cleaner & mirrorlist updater)

```bash
systemctl enable paccache.timer
systemctl enable reflector.timer
```

- 🚫 Disable hibernation-related targets (not used / not supported in this setup)

```bash
systemctl mask hibernate.target hybrid-sleep.target
```

> This disables hibernation and hybrid sleep at the systemd level.
> - Swap is encrypted with a non-persistent key, making hibernation unusable  
> - It prevents any accidental suspend-to-disk attempts  
> - It keeps the system configuration cleaner and more explicit
>  
> 💡 On KDE Plasma, this also removes the hibernation option from the power menu, making it cleaner and less confusing.

### 🧰 Step 29 — Configure Default System Editors

- 📝 Define default system editor (used by system tools like systemctl edit, git, etc.)

```bash
nvim /etc/environment
```

- Content:

```bash
EDITOR=nvim
VISUAL=nvim
```

- 🔄 Apply changes immediately (current shell)

```bash
export EDITOR=nvim VISUAL=nvim
```

### 🔑 Step 30 — Configure sudo

- 🛡️ Grant sudo to wheel group

```bash
visudo
```

- Content:

```bash
%wheel ALL=(ALL:ALL) ALL
```

### 🚧 Step 31 — Compilation Optimization (makepkg)

- 🧰 Tune makepkg flags for native arch, use /tmp for build

Replace any `-march` and `-mtune` flags with `-march=native`.

```bash
nvim /etc/makepkg.conf
```

- Content:

```bash
CFLAGS="-march=native -O2 -pipe ..."
MAKEFLAGS="-j$(nproc)"
BUILDDIR=/tmp/makepkg
```

- 🦀 Optimize Rust build flags

```bash
nvim /etc/makepkg.conf.d/rust.conf
```

- Content:

```bash
RUSTFLAGS="-C opt-level=2 -C target-cpu=native"
```

### 🚫 Step 32 — Disable Unused HDMI Audio and Wi-Fi Subsystem (Optional)

> ⚠️ **Hardware-specific configuration** — This step reflects the hardware used by this installation. Adapt or skip it depending on your hardware and requirements.

This configuration disables the automatic loading of two kernel modules that are not required for this particular setup.

**🔇 `snd_hda_intel` — HD Audio Driver**

- Provides support for Intel HDA-compatible audio controllers, including many onboard audio devices and HDMI/DisplayPort audio controllers.
- Can be blacklisted if these audio devices are not needed.
- **Warning:** This may also disable onboard analog audio or other audio outputs. Verify your sound hardware before applying this change.

**📡 `cfg80211` — Linux Wireless Configuration Subsystem**

- Provides the Linux kernel's wireless configuration framework.
- Handles wireless regulatory settings and provides the `nl80211` interface used by Wi-Fi management tools.
- Normally loads the `regulatory.db` database, supplied by the `wireless-regdb` package.
- Can be blacklisted on systems without Wi-Fi requirements, provided no other component depends on it.
- **Warning:** Do not blacklist this module if Wi-Fi is used.

**🛠️ Configuration**

Edit the blacklist configuration:

```bash
nvim /etc/modprobe.d/blacklist.conf
```

Add:

```conf
# Disable unused HD Audio driver
blacklist snd_hda_intel

# Disable unused Wi-Fi configuration subsystem
blacklist cfg80211
```

**✅ Verification after reboot**

```bash
lsmod | grep -E 'snd_hda_intel|cfg80211'
```

No output indicates that neither module is currently loaded.

Check for regulatory database errors:

```bash
journalctl -b -k | grep -Ei 'cfg80211|regulatory.db'
```

If Bluetooth is used, verify that it remains operational:

```bash
bluetoothctl show | grep -E 'Powered|PowerState'
```

**📝 Notes**

- Blacklisting prevents automatic loading through module aliases but does not necessarily prevent explicit module loading.
- Do not blacklist `rfkill` solely to disable `cfg80211`. It may also be used by Bluetooth and platform-specific drivers.
- On systems using Wi-Fi, keep `cfg80211` enabled and consider installing `wireless-regdb`:

```bash
pacman -S wireless-regdb
```

- On this particular system, `cfg80211` was successfully blacklisted without affecting Ethernet or Bluetooth.
- Rebuild the initramfs if a module being disabled is included in it; otherwise, this is generally unnecessary.

### 🔒 Step 33 — Disable Webcam Microphone (Optional)

> *⚠️ Hardware-specific configuration — this step reflects the hardware used by this installation and should be adapted or skipped depending on your own system and use case.*

- 🎙️ Block Logitech webcam microphone via udev rule

```bash
nvim /etc/udev/rules.d/90-blacklist-webcam-sound.rules
```

- Content:

```bash
# Disable webcam microphone
SUBSYSTEM=="usb", DRIVER=="snd-usb-audio", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="085c", ATTR{authorized}="0"
```

### ⚡ Step 34 — Allow games Group to Read CPU Power

- 🎮 Grant members of the `games` group permission to read CPU package energy consumption through the Linux RAPL powercap interface.

```bash
nvim /etc/udev/rules.d/70-intel-rapl.rules
```

- Content:

```bash
# Allow games group to read CPU Power
SUBSYSTEM=="powercap", KERNEL=="intel-rapl:0", RUN+="/usr/bin/chgrp games /sys/%p/energy_uj", RUN+="/usr/bin/chmod g+r /sys/%p/energy_uj"
```

> ✅ This ensures users in the `games` group can access CPU energy readings without requiring root privileges — useful for monitoring tools or performance overlays.

### 🔐 Step 35 — Set Root Password and Exit Chroot

- 🔑 Set root password and exit chroot

```bash
passwd root
exit
```

### 🧭 Step 36 — DNS Stub Resolver via systemd-resolved

> ⚠️ Only apply this step if you are using *systemd-networkd* (from Step 23)
> ⏭️ Skip this step if you selected *NetworkManager*

- 🔁 Link stub resolver to `/etc/resolv.conf`

```bash
ln -sf ../run/systemd/resolve/stub-resolv.conf /mnt/etc/resolv.conf
```

> 💡 This creates `/etc/resolv.conf` as a symbolic link to `/run/systemd/resolve/stub-resolv.conf`, which uses the local `127.0.0.53` DNS stub provided by `systemd-resolved`.
>
> The relative target path beginning with `../` is resolved relative to `/etc/resolv.conf`, not relative to the current working directory. After booting the installed system, the link therefore resolves correctly to:
>
> ```text
> /etc/resolv.conf
>     └── ../run/systemd/resolve/stub-resolv.conf
>             └── /run/systemd/resolve/stub-resolv.conf
> ```

### 🚪 Step 37 — Unmount, Reboot into Firmware Setup

- 👋 Unmount and reboot into UEFI/BIOS to check if Secure Boot is enabled

```bash
umount -R /mnt
systemctl reboot --firmware-setup
```

### 🔄 Step 38 — Firmware and UEFI Secure Boot DBX Updates

- 📦 Install the firmware update utility

```bash
pacman -S fwupd
```

- 🔄 Refresh the firmware metadata

```bash
fwupdmgr refresh
```

- 🔍 List detected devices and check for available updates

```bash
fwupdmgr get-devices
fwupdmgr get-updates
```

- 🚀 Apply all available firmware updates

```bash
fwupdmgr update
```

- 🔁 Reboot the system if required

```bash
systemctl reboot
```

- 🔍 Verify the firmware update status and Secure Boot configuration

```bash
fwupdmgr get-history
fwupdmgr get-devices
sbctl status
sbctl verify
```

> [!NOTE]
> The UEFI Secure Boot Forbidden Signature Database (`dbx`) contains
> revoked certificates, signatures and hashes used to prevent vulnerable
> or compromised EFI binaries from being loaded by the firmware.
>
> The Secure Boot keys and signature databases have distinct purposes:
>
> | Name | Description |
> |------|-------------|
> | `PK` | Platform Key — establishes platform ownership |
> | `KEK` | Key Exchange Key — authorizes signature database updates |
> | `db` | Authorized Signature Database — trusted certificates and hashes |
> | `dbx` | Forbidden Signature Database — revoked certificates and hashes |
>
> Updating the `dbx` does not replace the custom Secure Boot keys enrolled
> using `sbctl`.

> [!IMPORTANT]
> Firmware and UEFI Secure Boot DBX updates may change PCR `0`
> and/or PCR `7` measurements.
>
> This step is intentionally performed before TPM2 key enrollment
> to avoid unnecessary re-enrollment following initial firmware updates.
>
> Ensure that all pending firmware updates have been completed and
> Secure Boot remains enabled before proceeding to the next step.

### 🛡️ Step 39 — LUKS TPM2 Key Enrollment

- 🔒 Enroll the TPM2 key using PCR 0 (firmware), PCR 7 (Secure Boot state), and PCR 11 (signed UKI measurements)

```bash
systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 --tpm2-public-key=/etc/systemd/tpm2-pcr-public-key-initrd.pem --tpm2-public-key-pcrs=11 /dev/nvme0n1p2
```

> [!IMPORTANT]
> PCR `0` and PCR `7` are bound to their current measured values, while PCR `11` is authorized through signatures generated by `ukify` using the configured PCR signing key.
>
> This allows updated UKIs to be authorized without re-enrolling TPM2, provided their PCR `11` measurements are correctly signed using the same key.
>
> Firmware updates or Secure Boot configuration changes may still require TPM2 re-enrollment.

> [!NOTE]
> 🔍 **Optional verification — UKI, Secure Boot and TPM2**
>
> The following commands can be used to verify the configuration or troubleshoot boot-related issues:
>
> * Check TPM2 enrollment
>
>  ```bash
> systemd-cryptenroll /dev/nvme0n1p2
> ```
>
> * Inspect initialized NvPCRs
>
>  ```bash
> systemd-analyze nvpcrs
> ```
>
> * Verify PCR sections embedded in the UKI
>
>  ```bash
> objdump -h /efi/EFI/Linux/arch-linux.efi | grep -E '\.pcrpkey|\.pcrsig'
> objdump -h /efi/EFI/Linux/arch-linux-fallback.efi | grep -E '\.pcrpkey|\.pcrsig'
> ```
>
> The `.pcrpkey` and `.pcrsig` sections contain the public key and signed PCR policies used to authorize the measured UKI state. These signatures are separate from the Secure Boot signatures applied using `sbctl`.
> 
> The TPM2 enrollment explicitly combines fixed PCR measurements `0+7` with the signed PCR `11` policy.

> [!NOTE]
> 🔐 **TPM2 re-enrollment — If required**
>
> Future firmware or UEFI Secure Boot DBX updates may change
> PCR `0` and/or PCR `7` measurements.
>
> If automatic LUKS unlocking fails after an update, unlock the
> encrypted partition using your LUKS passphrase.
>
> After verifying that Secure Boot remains enabled and that your
> LUKS passphrase is functional, proceed with TPM2 re-enrollment.
>
> First, remove all existing TPM2 enrollments:
>
> ```bash
> systemd-cryptenroll --wipe-slot=tpm2 /dev/nvme0n1p2
> ```
>
> Then, enroll a new TPM2 key using the updated PCR measurements:
>
> ```bash
> systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 --tpm2-public-key=/etc/systemd/tpm2-pcr-public-key-initrd.pem --tpm2-public-key-pcrs=11 /dev/nvme0n1p2
> ```
>
> Verify the new TPM2 enrollment:
>
> ```bash
> systemd-cryptenroll /dev/nvme0n1p2
> ```
>
> This procedure removes previous TPM2 enrollments and creates
> a new one using the current PCR `0` and PCR `7` measurements,
> while retaining the signed PCR `11` policy and preserving
> existing LUKS passphrase slots.
>
> Reboot the system to verify that automatic LUKS unlocking
> works correctly.

### 🎮 Step 40 — Shared Games Directory (Multi-user Steam Library...)

- 🕹️ Allow access and inheritance for users in the `games` group via ACL

```bash
chown root:games /opt/games
chmod 2775 /opt/games
setfacl -dm g:games:rwx /opt/games
```

> 💡 **Shared directory permissions explained**
>
> **`chown root:games /opt/games`**
>
> Assigns ownership of the directory to the `root` user and
> the `games` group.
>
> This keeps administrative ownership under root control while
> allowing authorized users belonging to the `games` group to
> share and manage game files.
>
> **`chmod 2775 /opt/games`**
>
> Configures the directory permissions and enables the
> Set Group ID (SGID) bit.
>
> | Value | Meaning |
> | ----- | ------- |
> | `2`   | SGID — Enables group ownership inheritance |
> | `7`   | Owner — Read, write and execute (`rwx`) |
> | `7`   | Group — Read, write and execute (`rwx`) |
> | `5`   | Others — Read and execute (`r-x`) |
>
> When the SGID bit is set on a directory, newly created files
> and subdirectories inherit the group ownership of their parent
> directory instead of the primary group of the user creating them.
>
> Newly created subdirectories also inherit the SGID bit,
> maintaining consistent group ownership throughout the
> directory hierarchy.
>
> **`setfacl -dm g:games:rwx /opt/games`**
>
> Defines a default Access Control List (ACL) granting the
> `games` group read, write and execute permissions.
>
> - `-d`: Applies the configuration to the default ACL.
> - `-m`: Modifies the specified ACL entry.
> - `g:games:rwx`: Grants the `games` group read, write and
>   execute permissions.
>
> Default ACLs are inherited by newly created files and
> subdirectories, subject to the permissions requested by
> the application when creating them.
>
> Regular files do not automatically become executable simply
> because the default ACL includes execute permissions.
>
> Unlike SGID, which ensures group ownership inheritance,
> default ACLs help maintain consistent access permissions
> between multiple users, including when their usual umask
> would otherwise prevent group write access.
>
> Together, SGID and default ACLs provide a consistent shared
> directory structure suitable for multi-user game libraries.

> [!NOTE]
> Users must belong to the `games` group to benefit from
> shared write access.
>
> This configuration is intended for trusted local users.
> Group members can modify or delete shared game files.
>
> Sharing a Steam library does not automatically share game
> licenses, user-specific settings or saved games.
>
> Some applications may explicitly modify file permissions
> or ownership, which can affect shared access.

- 🔍 Verify directory ownership, permissions and ACL configuration

```bash
ls -ld /opt/games
getfacl /opt/games
```

### 🧩 Step 41 — Configure Snapper after Reboot

- 🔌 Unmount the default /.snapshots subvolume

```bash
umount /.snapshots
```

- 🗑️ Delete it to avoid conflicts with our custom mount

```bash
rm -r /.snapshots
```

- 🛠️ Initialize Snapper for root filesystem

```bash
snapper -c root create-config /
```

- ❌ Delete the subvolume Snapper just created (we’ll remount it ourselves)

```bash
btrfs subvolume delete /.snapshots
```

- 📂 Recreate the mount point and mount it

```bash
mkdir /.snapshots
mount /.snapshots
```

- 🔐 Secure the directory

```bash
chmod 750 /.snapshots
```

> 💡 **Snapper configuration explained**
>
> ### Automatic snapshot management
>
> **`TIMELINE_CREATE="yes"`**
>
> Enables automatic timeline snapshot creation.
>
> When `snapper-timeline.timer` is enabled, Snapper periodically
> creates snapshots of the root filesystem, normally once per hour.
>
> **`TIMELINE_CLEANUP="yes"`**
>
> Enables automatic cleanup of timeline snapshots according to
> the retention policy defined below.
>
> Cleanup operations are performed periodically through
> `snapper-cleanup.timer`.
>
> ### Number-based snapshot retention
>
> The number cleanup algorithm manages snapshots assigned to
> the `number` cleanup policy, including pre/post snapshots
> created by snap-pac during Pacman transactions.
>
> **`NUMBER_MIN_AGE="1800"`**
>
> Defines the minimum age, in seconds, before a snapshot
> becomes eligible for number-based cleanup.
>
> A value of `1800` corresponds to 30 minutes.
>
> This prevents recently created snapshots from being
> immediately removed when retention limits are exceeded.
>
> **`NUMBER_LIMIT="10"`**
>
> Defines the retention limit for regular snapshots managed
> by the number cleanup algorithm.
>
> This allows previous system states to be retained for
> recovery after package installations, upgrades or removals.
>
> **`NUMBER_LIMIT_IMPORTANT="10"`**
>
> Defines the retention limit for snapshots explicitly marked
> as important through the `important=yes` userdata attribute.
>
> Important snapshots are managed with a separate retention
> limit, allowing critical system recovery points to be
> preserved independently of regular snapshots.
>
> Note that pre/post snapshots are individual snapshots,
> not a single snapshot representing an entire transaction.
>
> ### Timeline-based snapshot retention
>
> The timeline cleanup algorithm preserves periodic snapshots
> according to hourly, daily, weekly, monthly and yearly
> retention categories.
>
> **`TIMELINE_MIN_AGE="1800"`**
>
> Defines the minimum age, in seconds, before a timeline
> snapshot becomes eligible for automatic cleanup.
>
> A value of `1800` corresponds to 30 minutes.
>
> **`TIMELINE_LIMIT_HOURLY="5"`**
>
> Retains timeline snapshots for up to five hourly periods,
> providing short-term recovery points throughout the day.
>
> **`TIMELINE_LIMIT_DAILY="7"`**
>
> Retains timeline snapshots for up to seven daily periods,
> providing recovery points covering approximately one week.
>
> **`TIMELINE_LIMIT_WEEKLY="0"`**
>
> Disables dedicated weekly snapshot retention.
>
> **`TIMELINE_LIMIT_MONTHLY="0"`**
>
> Disables dedicated monthly snapshot retention.
>
> **`TIMELINE_LIMIT_YEARLY="0"`**
>
> Disables dedicated yearly snapshot retention.
>
> This retention policy prioritizes recent system recovery
> points while limiting long-term snapshot accumulation.

> [!NOTE]
> **Snapshot scope and retention behavior**
>
> In Arch Aegis, Snapper manages snapshots of the root BTRFS
> subvolume (`@`) only.
>
> Separate subvolumes such as `@home`, `@games`, `@virt`,
> `@log`, `@cache`, `@swap` and `@efibck` are not included
> in root filesystem snapshots.
>
> Number-based and timeline-based cleanup policies operate
> independently.
>
> Retention limits do not necessarily represent an absolute
> maximum number of snapshots. Minimum age restrictions,
> pre/post snapshot relationships and overlapping timeline
> retention categories may affect the actual snapshot count.
>
> Manually created snapshots without an assigned cleanup
> algorithm are not automatically removed by these policies.
>
> BTRFS snapshots use Copy-on-Write (CoW), meaning that
> unchanged data blocks are shared between snapshots and
> the active filesystem.
>
> Disk space consumption increases as shared data is modified
> or deleted over time.
>
> Snapshots provide local system recovery capabilities but
> are not a replacement for independent external backups.

### 🛡️ Step 42 — Custom Pacman Hook to Backup /efi

- 🪝 Create a hook to automatically backup /efi before critical updates

```bash
mkdir /etc/pacman.d/hooks
nvim /etc/pacman.d/hooks/10-efi_backup.hook
```

- Content:

<details>
<summary>📄 <code>10-efi_backup.hook</code> content (click to expand)</summary>

```bash
## PACMAN EFI BACKUP HOOK
## /etc/pacman.d/hooks/10-efi_backup.hook

[Trigger]
Type = Path
Operation = Install
Operation = Upgrade
Operation = Remove
Target = usr/lib/initcpio/*
Target = usr/lib/firmware/*
Target = usr/lib/modules/*/extramodules/
Target = usr/lib/modules/*/vmlinuz
Target = usr/src/*/dkms.conf

[Trigger]
Type = Package
Operation = Install
Operation = Upgrade
Operation = Remove
Target = mkinitcpio
Target = mkinitcpio-git

[Action]
Description = Backing up /efi...
When = PreTransaction
Exec = /usr/local/sbin/efi_backup.sh
```

</details>

- ✍️ Create the backup script

```bash
nvim /usr/local/sbin/efi_backup.sh
```

- Content:

<details>
<summary>📄 <code>efi_backup.sh</code> content (click to expand)</summary>

```bash
#!/bin/bash

## SCRIPT EFI BACKUP
## /usr/local/sbin/efi_backup.sh

set -e

BACKUP_DIR="/.efibackup"
BACKUP_COUNT=3

if [ ! -d "$BACKUP_DIR" ]; then
    mkdir -p "$BACKUP_DIR"
fi

if tar -czf "$BACKUP_DIR/efi-$(date +%Y%m%d-%H%M%S).tar.gz" -C / efi; then
    ls -1t "$BACKUP_DIR"/efi-*.tar.gz | \
        tail -n +$((BACKUP_COUNT + 1)) | \
        xargs -r rm --
fi
```

</details>

- ✅ Make it executable

```bash
chmod 750 /usr/local/sbin/efi_backup.sh
```

### ⏲️ Step 43 — Enable Maintenance Timers

- 🕒 Enable periodic TRIM for SSD/NVMe storage

> 💡 `fstrim.timer` provides periodic TRIM for mounted filesystems that support it. BTRFS additionally uses `discard=async` in this configuration, while continuous `discard` is intentionally not enabled on the FAT32 EFI System Partition.

```bash
systemctl enable fstrim.timer
```

- 📸 Enable automatic timeline snapshots

```bash
systemctl enable snapper-timeline.timer
```

- 🧼 Enable automatic snapshot cleanup

```bash
systemctl enable snapper-cleanup.timer
```

### 🧷 Step 44 — Enable Pacman Transaction Snapshots

- 🧩 Install snap-pac to snapshot before and after pacman operations

```bash
pacman -S snap-pac
```

### 🗑️ Step 45 — Clean Snapper Initial Snapshots Manually

- 📋 List snapshots

```bash
snapper -c root list
```

- 🧹 Delete a range of snapshots (e.g., snapshots 1 to 2)

```bash
snapper -c root delete 1-2
```

- 🔍 Check for residual snapshot directories

```bash
ls -la /.snapshots/
```

- 🧹 Remove any remaining empty snapshot directories

```bash
rm -rf /.snapshots/*
```

- 🔄 Restart the Snapper daemon

```bash
systemctl restart snapperd.service
```

- 🔍 Verify that no previous snapshots or residual directories remain

```bash
snapper -c root list
ls -la /.snapshots/
```

> 💡 **Why remove residual directories and restart Snapper?**
>
> After deleting all initial snapshots, empty numbered directories
> may remain under `/.snapshots`.
>
> Additionally, the Snapper daemon may retain snapshot numbering
> information in memory.
>
> Removing residual empty directories and restarting
> `snapperd.service` allows Snapper to reinitialize its internal
> snapshot state.
>
> This ensures a clean starting point before creating the initial
> system snapshot.
>
> ⚠️ Only remove empty residual directories. Existing BTRFS
> snapshots must be deleted using Snapper rather than manually
> removing their directories.

### 📸 Step 46 — Take Initial System Snapshot

- 🧊 Manually create the first system snapshot after full setup

```bash
snapper -c root create -d "init"
```

- 🔍 Verify the initial snapshot

```bash
snapper -c root list
```

> 💡 The initial system snapshot should now be assigned ID `1`,
> provided that all previous snapshots and residual directories
> have been removed and no new automatic snapshot has been created.
>
> Since no cleanup algorithm is assigned to this snapshot,
> it will not be automatically removed by the number-based
> or timeline-based cleanup policies.
>
> This snapshot serves as a permanent initial system recovery
> point until explicitly deleted.

### 🔎 Step 47 — System Verification (Optional)

- 🩺 Check for failed systemd services after `reboot`

```bash
systemctl --failed
```

---

## 🛟 Disaster Recovery — Restore a BTRFS Snapshot & EFI Backup

If the system becomes completely unbootable after a system upgrade, Arch Aegis can be restored from an Arch Linux installation medium by combining:

- 📸 The BTRFS snapshot created before the failed Pacman transaction.
- 💾 The EFI System Partition backup created before the same transaction.

This is particularly important after a kernel upgrade because the Unified Kernel Image stored on the EFI System Partition and the kernel modules stored inside the root filesystem must remain consistent.

```text
Previous BTRFS snapshot
└── /usr/lib/modules/<previous-kernel>
            │
            │
            └──────────────┐
                           │
Previous EFI backup        │
└── /EFI/Linux/            │
    ├── arch-linux.efi ────┤
    └── arch-linux-fallback.efi
                           │
                           ▼
                 Consistent boot state
```

> 💡 Restoring only an older UKI may not be sufficient after a kernel upgrade because the corresponding kernel modules may no longer exist in the current root filesystem.
>
> Restoring the BTRFS root snapshot together with the corresponding EFI backup restores the kernel, initramfs, kernel modules and userspace to a consistent previous state.

### 🔐 Step 1 — Prepare for Recovery

Boot from an Arch Linux installation USB drive.

> ⚠️ **Secure Boot:** The Arch Linux installation medium may not be trusted by the Secure Boot keys enrolled on the system.
>
> If the firmware refuses to boot the Arch Linux USB drive, temporarily disable **Secure Boot** from the UEFI firmware settings.
>
> Secure Boot should be re-enabled after the rollback has been completed and before returning to normal system operation.

> 🔑 **LUKS recovery passphrase:** TPM2 automatic unlocking should not be relied upon from the Arch Linux live environment.
>
> Make sure the LUKS recovery passphrase is available before starting the recovery procedure. It provides an independent method of unlocking the encrypted system volume when TPM2 automatic unlocking is unavailable.

Once the Arch Linux live environment has started, identify the system partitions if necessary:

```bash
lsblk -f
```

### 🔓 Step 2 — Unlock the LUKS Container

Open the encrypted BTRFS partition:

```bash
cryptsetup open /dev/nvme0n1p2 cryptarch
```

Enter the LUKS recovery passphrase when prompted.

The decrypted BTRFS filesystem becomes available as:

```text
/dev/mapper/cryptarch
```

### 🌳 Step 3 — Mount the BTRFS Top-Level

Mount the BTRFS top-level subvolume, which always has the reserved subvolume ID `5`:

```bash
mount -o subvolid=5 /dev/mapper/cryptarch /mnt
```

> 💡 **Why `subvolid=5`?**
>
> BTRFS automatically creates a top-level subvolume with the reserved ID `5`. All Arch Aegis subvolumes such as `@`, `@home`, `@snapshots` and `@efibck` exist below this top-level.
>
> During normal operation, `subvol=@` is mounted as the system root. During recovery, however, the BTRFS top-level must be mounted so that the subvolumes themselves can be accessed and manipulated.
>
> Mounting `subvolid=5` therefore exposes the complete BTRFS subvolume hierarchy:
>
> ```text
> BTRFS top-level (ID 5)
> ├── @
> ├── @swap
> ├── @snapshots
> ├── @efibck
> ├── @log
> ├── @cache
> ├── @tmp
> ├── @virt
> ├── @home
> ├── @srv
> └── @games
> ```

Verify the available subvolumes:

```bash
btrfs subvolume list /mnt
```

### 📸 Step 4 — Identify & Verify the Snapshot to Restore

List the available Snapper snapshots:

```bash
ls -lah /mnt/@snapshots
```

Snapshots are stored using their Snapper snapshot IDs:

```text
@snapshots/
├── 40/
├── 41/
└── 42/
```

The actual BTRFS snapshot is located inside:

```text
/mnt/@snapshots/<SNAPSHOT_ID>/snapshot
```

Arch Aegis uses `snap-pac`, which normally creates a **pre/post snapshot pair** around Pacman transactions:

```text
41    pre     ← System state before the Pacman transaction
42    post    ← System state after the Pacman transaction
```

When recovering from a failed upgrade, the snapshot to restore is normally the **`pre` snapshot associated with the failed Pacman transaction**, not necessarily the snapshot with the highest ID.

Inspect the available snapshots and their metadata:

```bash
snapper -c root list
```

If Snapper cannot be used directly from the live environment, inspect the metadata stored in each snapshot directory:

```bash
grep -E '<type>|<date>|<description>|<pre_num>' /mnt/@snapshots/*/info.xml
```

You can also inspect a specific snapshot:

```bash
cat /mnt/@snapshots/<SNAPSHOT_ID>/info.xml
```

> 💡 **Snapshot selection:** `snap-pac` creates a `pre` snapshot before the Pacman transaction and a corresponding `post` snapshot afterwards.
>
> For rollback after a problematic upgrade, select the **`pre` snapshot**, because it represents the system state before package modifications were applied.
>
> The `post` snapshot may have a higher Snapper ID, so the highest snapshot ID must **not** be used as the sole selection criterion.
>
> Verify the snapshot type, creation date and description in `info.xml` and ensure that they correspond to the failed Pacman transaction.
>
> ⚠️ Snapper stores the `<date>` value in `info.xml` in **UTC**. Take the difference between UTC and local time into account when comparing it with other timestamps.

### 💾 Step 5 — Identify & Verify the Corresponding EFI Backup

The EFI backups are stored inside the dedicated `@efibck` subvolume.

List them from newest to oldest:

```bash
ls -lht /mnt/@efibck
```

For example:

```text
efi-20260908-123001.tar.gz
efi-20260905-184210.tar.gz
efi-20260901-093455.tar.gz
```

Under the normal Arch Aegis upgrade workflow, the **most recent EFI backup** should normally be the backup created immediately before the failed Pacman transaction.

In this example:

```text
efi-20260908-123001.tar.gz    ← Most recent EFI backup
```

should normally correspond to the most recent pre-upgrade BTRFS snapshot identified in the previous step.

Compare the timestamp of the EFI backup with the snapshot metadata:

```bash
cat /mnt/@snapshots/<SNAPSHOT_ID>/info.xml
```

and:

```bash
ls -lht /mnt/@efibck
```

The snapshot and EFI backup should both correspond to the system state immediately before the failed transaction.

> 💡 **Recovery pair:** Under the normal Arch Aegis upgrade workflow, the **`pre` snapshot created by `snap-pac` for the failed Pacman transaction** and the EFI backup created immediately before that same transaction form the expected recovery pair.
>
> The Snapper snapshot should be verified through its `info.xml` metadata, while the EFI backup can be identified from the timestamp embedded in its filename and its filesystem modification time.
>
> ⚠️ Always verify that both correspond to the same pre-upgrade period before restoring them. This is especially important after a kernel upgrade because the signed UKI stored on the EFI System Partition and the corresponding kernel modules stored in `/usr/lib/modules` must remain consistent.

### 🛡️ Step 6 — Preserve the Broken Root Subvolume

Do not immediately delete the current broken root.

Rename it instead:

```bash
mv /mnt/@ /mnt/@broken
```

The failed root filesystem is now preserved as:

```text
@broken
```

This provides an additional recovery layer in case files need to be retrieved from the failed system or the rollback needs to be investigated.

Verify:

```bash
btrfs subvolume list /mnt
```

You should now see both the Snapper snapshots and the preserved broken root:

```text
@broken
@snapshots
@efibck
...
```

> 💡 Keeping the failed root temporarily makes the rollback reversible. `@broken` should only be deleted after the restored system has successfully booted and has been validated.

### ⏪ Step 7 — Restore the Root Snapshot

Create a new writable `@` subvolume from the selected Snapper snapshot:

```bash
btrfs subvolume snapshot /mnt/@snapshots/<SNAPSHOT_ID>/snapshot /mnt/@
```

For example:

```bash
btrfs subvolume snapshot /mnt/@snapshots/42/snapshot /mnt/@
```

Verify that the new root subvolume has been created:

```bash
btrfs subvolume list /mnt
```

The layout should now contain:

```text
@
@broken
@snapshots
@efibck
...
```

The new `@` contains the root filesystem from the selected snapshot, including the previous kernel modules stored under:

```text
/usr/lib/modules/
```

> 💡 The original Snapper snapshot remains untouched. A new writable BTRFS snapshot is created from it and becomes the restored `@` root subvolume.
>
> The separate Arch Aegis subvolumes such as `@home`, `@log`, `@cache`, `@virt` and `@games` are not rolled back because they exist independently from the root `@` snapshot.

### 🖥️ Step 8 — Mount the EFI System Partition

Create a temporary mount point for the EFI System Partition:

```bash
mkdir -p /mnt/esp
```

Mount the EFI System Partition using the normal Arch Aegis mount options:

```bash
mount -o rw,noatime,nodev,nosuid,noexec,fmask=0022,dmask=0022 /dev/nvme0n1p1 /mnt/esp
```

Verify its current contents if desired:

```bash
ls -lah /mnt/esp
```

### 💾 Step 9 — Restore the EFI Backup

Remove the contents of the current EFI System Partition:

```bash
rm -rf /mnt/esp/*
```

Restore the selected EFI backup:

```bash
tar -xzf /mnt/@efibck/efi-YYYYMMDD-HHMMSS.tar.gz \
    --strip-components=1 \
    -C /mnt/esp
```

For example:

```bash
tar -xzf /mnt/@efibck/efi-20260907-120501.tar.gz \
    --strip-components=1 \
    -C /mnt/esp
```

> 💡 Arch Aegis EFI backups are created from `/efi`, therefore the archive contains an `efi/` top-level directory.
>
> `--strip-components=1` removes this directory level during extraction so that its contents are restored directly to the root of the mounted EFI System Partition.

Verify the restored UKIs:

```bash
ls -lh /mnt/esp/EFI/Linux
```

The restored EFI System Partition should contain the previous signed UKIs:

```text
arch-linux.efi
arch-linux-fallback.efi
```

### 🔒 Step 10 — Cleanly Unmount the Filesystems

Unmount the EFI System Partition:

```bash
umount /mnt/esp
```

Unmount the BTRFS filesystem:

```bash
umount /mnt
```

Close the LUKS container:

```bash
cryptsetup close cryptarch
```

### 🔄 Step 11 — Re-enable Secure Boot & Reboot

Reboot the system:

```bash
reboot
```

If Secure Boot was temporarily disabled to boot the Arch Linux installation medium:

1. Enter the UEFI firmware settings.
2. Re-enable **Secure Boot**.
3. Remove the Arch Linux installation medium.
4. Boot the restored **Arch Linux** EFI entry normally.

The system should now boot using the restored previous state:

```text
Restored EFI backup
        │
        ├── arch-linux.efi
        └── arch-linux-fallback.efi
                    │
                    ▼
            Restored @ snapshot
                    │
                    ├── Previous userspace
                    └── Previous kernel modules
```

Once the system has successfully booted, verify the Secure Boot state:

```bash
sbctl status
```

The restored signed UKI should once again boot through the normal Secure Boot chain.

### 🧪 Step 12 — Validate the Restored System

Before deleting the preserved broken root, verify that the restored system is operating correctly.

Check the running kernel:

```bash
uname -r
```

Verify that the corresponding kernel modules are available:

```bash
ls /usr/lib/modules/$(uname -r)
```

Verify the Secure Boot state:

```bash
sbctl status
```

Verify the mounted BTRFS subvolumes:

```bash
findmnt -t btrfs
```

The system should now be running from the previous consistent state.

### 🧹 Step 13 — Remove the Broken Root After Validation

Only after the restored system has successfully booted and has been fully validated should the preserved broken root be removed.

Mount the BTRFS top-level:

```bash
sudo mount -o subvolid=5 /dev/mapper/cryptarch /mnt
```

Verify that `@broken` is present:

```bash
sudo btrfs subvolume list /mnt
```

Delete the broken root subvolume:

```bash
sudo btrfs subvolume delete /mnt/@broken
```

> 💡 If `@broken` contains nested BTRFS subvolumes, they must be removed before the parent `@broken` subvolume can be deleted. Systemd may automatically create nested subvolumes such as `/var/lib/machines` and `/var/lib/portables` on BTRFS systems.
>
> If these automatically created subvolumes are empty or their contents are no longer required, delete them first:
>
> ```bash
> sudo btrfs subvolume delete /mnt/@broken/var/lib/machines
> sudo btrfs subvolume delete /mnt/@broken/var/lib/portables
> ```
>
> Once all nested subvolumes have been removed, the parent `@broken` subvolume can be safely deleted.

Unmount the BTRFS top-level:

```bash
sudo umount /mnt
```

> ⚠️ Do not delete `@broken` until the restored system has successfully booted and all required data has been verified.
>
> Keeping it temporarily provides a final recovery path if something was missing from the selected snapshot.

### 🛡️ Recovery Strategy Summary

Under the normal Arch Aegis upgrade workflow:

```text
                     Pacman Transaction
                            │
                  Before modifications
                            │
             ┌──────────────┴──────────────┐
             │                             │
             ▼                             ▼
      BTRFS Snapshot                  EFI Backup
    Highest Snapper ID              Latest timestamp
             │                             │
             │                             │
             └──────────────┬──────────────┘
                            │
                     Pre-upgrade state
                            │
                            ▼
                       System Upgrade
                            │
                            ▼
                        Boot Failure
                            │
                            ▼
                    Arch Linux Live ISO
                            │
                            ▼
                  Mount BTRFS ID 5
                            │
             ┌──────────────┴──────────────┐
             │                             │
             ▼                             ▼
      Preserve current @             Restore EFI
        as @broken                     backup
             │                             │
             ▼                             │
    Restore latest valid                   │
       root snapshot                       │
             │                             │
             └──────────────┬──────────────┘
                            ▼
                 Previous consistent state
                            │
                            ▼
                  Secure Boot re-enabled
                            │
                            ▼
                       Normal Boot
                            │
                            ▼
                    Validate system
                            │
                            ▼
                  Delete @broken
```

This recovery strategy restores both components required for a consistent boot environment:

- The BTRFS root snapshot restores the previous userspace and kernel modules.
- The EFI backup restores the corresponding signed Unified Kernel Images.
- The failed root is preserved as `@broken` until recovery has been validated.
- Independent subvolumes remain untouched by the root rollback.
- Secure Boot is restored before returning to normal system operation.

This allows a failed kernel or system upgrade to be rolled back without reinstalling Arch Linux while preserving multiple recovery layers throughout the process.

---

## ❓ FAQ

### ❓ Why no bootloader?

Because **UKI** allows booting the kernel directly from the EFI partition — no need for GRUB or systemd-boot.

### ❓ Can I use this on my laptop?

Yes — the architecture is well suited to modern laptops with TPM2 and Secure Boot, provided the hardware-specific steps are adapted accordingly.

---

## 🛠 Requirements

- 🖥️ UEFI firmware
- 🧩 TPM 2.0 module
- 🧷 Secure Boot support
- 💿 Recent Arch Linux ISO
- 🌐 Internet access
- 🧮 NVMe drive with 4K physical block size

---

## 📜 License

Licensed under the [MIT License](LICENSE).
Feel free to use, modify, and share!

---

## 👤 Author

Crafted with ❤️ by [joan31](https://github.com/joan31)

> _"Build it clean. Secure it by design. Recover it with confidence."_
