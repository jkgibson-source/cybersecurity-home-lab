# Operation VoidSkorp
## Installing Void Linux ARM64 on CyberSkorp10 Through UTM

**Project:** The Burrow — Legacy Hardware Rehabilitation<br>
**Date:** November 13–14, 2026<br>
**Host device:** CyberSkorp10 — Apple iPhone 11 Pro<br>
**Guest system:** Void Linux ARM64 (aarch64)<br>
**Status:** Core installation complete — independently bootable, networked, SSH-accessible

---

## 1. Executive Summary

Operation VoidSkorp successfully established an independently bootable Void Linux ARM64 environment on CyberSkorp10, a repurposed Apple iPhone 11 Pro running iOS 27.0.1.

Using UTM, StikDebug, LocalDevVPN, and Apple's developer-pairing infrastructure, the experiment progressed from booting a live Linux ISO to installing a persistent Linux system on an 8 GiB virtual disk.

The completed installation includes:

- Linux kernel 6.18.63_1
- GPT-partitioned virtual storage
- ARM64 UEFI bootloader
- Persistent ext4 root filesystem
- Functional DHCP networking
- OpenSSH server
- Remote administration from EagleEye11
- Dedicated user account with sudo privileges

The project required no iOS jailbreak, firmware replacement, or modification of the iPhone's native partitions.

**Result:** CyberSkorp10 successfully operates a full Linux guest system under iOS, with remote management available through the Burrow network.

## 2. Project Motivation

CyberSkorp10 was already a functioning member of the Burrow, with Alpine Linux available through iSH.

The objective was not to replace iOS or duplicate the Debian environment already present on Luck13, but to explore a different Linux distribution and a more complete Linux execution environment.

Void Linux was selected for its lightweight design, independent package ecosystem, and runit service management system.

An additional objective was to investigate whether developer-level access on iOS 27 could support accelerated emulation without jailbreaking the device.

## 3. Hardware and Software

| Component | Configuration |
|---|---|
| Host | Apple iPhone 11 Pro (CyberSkorp10) |
| Processor | Apple A13 Bionic |
| Physical RAM | 4 GB |
| Host OS | iOS 27.0.1 |
| Emulation software | UTM 5.0.8 |
| JIT tooling | StikDebug 3.2.2 |
| Network support | LocalDevVPN |
| Guest distribution | Void Linux aarch64, glibc |
| Installed guest kernel | Linux 6.18.63_1 |
| Guest RAM | 1024 MiB |
| Virtual storage | 8 GiB |
| Emulated networking | VirtIO, QEMU user-mode NAT |
| Remote management | OpenSSH |
| Administration workstation | EagleEye11, Apple Silicon Mac mini |

### Initial UTM configuration

- **Architecture:** ARM64
- **Machine:** QEMU ARM Virtual Machine
- **Boot media:** `void-live-aarch64-20250202-base.iso`
- **Display:** VirtIO GPU
- **Hardware OpenGL acceleration:** Disabled
- **Storage:** 8 GiB VirtIO virtual disk
- **Network:** VirtIO network adapter
- **Virtualization:** Unavailable; QEMU emulation used

## 4. Developer Access and JIT Preparation

Before creating the virtual machine, CyberSkorp10 was configured for iOS developer access.

Developer Mode was initially absent from Settings despite local-network permissions being enabled for LL Pair.

Using EagleEye11, the following command successfully revealed the Developer Mode setting:

```bash
idevicedevmodectl -u <DEVICE_UDID> reveal
```

The device reported that the Developer Mode menu had been revealed successfully.

Developer Mode was then enabled through iOS Settings.

LL Pair subsequently generated a pairing file. StikDebug imported the pairing credentials, and LocalDevVPN established a local debugging network tunnel.

UTM was installed using Sideloadly and appeared as an eligible debugging target within StikDebug.

**Verification limitation:** UTM successfully executed the Void Linux guest after being launched through StikDebug. However, no independent JIT status or performance benchmark was captured. Successful Linux execution does not, by itself, prove that every JIT optimization was active.

## 5. First Void Linux Boot

The live ARM64 ISO booted successfully in UTM.

GRUB 2.12 appeared, followed by the Linux console and the `void-live` login prompt.

The live environment was accessed using its documented credentials.

System inspection confirmed:

```bash
uname -a
free -h
lsblk
ip -br addr
ping -c 3 voidlinux.org
```

### Initial observations

- ARM64 Linux kernel booted successfully.
- A root shell was available.
- The virtual disk appeared as `/dev/vda`.
- VirtIO networking initialized successfully.
- DHCP assigned `<redacted>`.
- Internet connectivity and DNS resolution worked.
- Guest memory consumption was relatively low.

A representative `free -h` result indicated approximately 138 MiB used within the guest, with roughly 825 MiB available.

These values describe guest memory usage only. They do not include the full host-side memory cost of UTM, QEMU, graphics, and iOS.

## 6. Memory Pressure and Stability

During experimentation, iOS warned that UTM was consuming excessive memory and might be terminated.

Interruptions also occurred when switching from UTM to other applications.

The following limitations were observed:

- Backgrounding UTM could interrupt VM execution.
- JIT authorization was not always retained across launches.
- iOS memory pressure could threaten the active VM.
- SSH sessions were lost when the guest or UTM restarted.

After unnecessary applications were closed, the VM appeared more stable while kept in the foreground.

The guest's 1 GiB RAM allocation was retained.

**Operational conclusion:** For reliable interactive sessions, UTM should remain in the foreground. A lower guest memory allocation may be worth testing if memory-pressure warnings return.

## 7. Manual Disk Installation

The ARM64 live image did not support the usual `void-installer` workflow.

The installation therefore proceeded using manual partitioning and XBPS bootstrap.

### GPT partition layout

| Partition | Size | Filesystem | Purpose |
|---|---|---|---|
| `/dev/vda1` | 512 MiB | FAT32 | EFI System Partition |
| `/dev/vda2` | Approximately 7.5 GiB | ext4 | Linux root filesystem |

Partitions were created using `cfdisk`.

Filesystems were initialized with:

```bash
mkfs.vfat -F 32 -n EFI /dev/vda1
mkfs.ext4 -L VoidSkorp /dev/vda2
```

The installation targets were mounted:

```bash
mount /dev/vda2 /mnt
mkdir -p /mnt/boot/efi
mount /dev/vda1 /mnt/boot/efi
```

Void's XBPS repository signing keys were copied into the installation.

### Bootstrap installation

The successful ARM64 repository path was:

```text
https://repo-default.voidlinux.org/current/aarch64
```

The base installation command was:

```bash
XBPS_ARCH=aarch64 xbps-install -S -r /mnt \
  -R https://repo-default.voidlinux.org/current/aarch64 \
  base-system linux
```

The original attempt using the repository root without `/aarch64` failed because the expected architecture metadata was unavailable at that path.

After correcting the URL, the transaction completed successfully:

- **132 packages downloaded**
- **132 packages installed**
- **132 packages configured**
- **Linux kernel and initramfs generated**

The resulting installed kernel was `6.18.63_1`.

## 8. Filesystem Configuration

The installation's filesystem table was generated using:

```bash
xgenfstab -U /mnt > /mnt/etc/fstab
```

The resulting `/etc/fstab` contained the following filesystem assignments:

| Mount point | UUID | Type |
|---|---|---|
| `/` | `<redacted>` | ext4 |
| `/boot/efi` | `<redacted>` | vfat |
| `/tmp` | tmpfs | tmpfs |

The live environment's `/dev`, `/proc`, `/sys`, and `/run` were mounted into the installed filesystem before entering its chroot.

The installed system was accessed with:

```bash
chroot /mnt /bin/bash
```

The hostname was configured as:

```text
voidskorp
```

A root password was established, and the live environment's working DNS resolver configuration was copied into the installation.

## 9. Service Configuration

Void Linux uses runit for service supervision.

The `dhcpcd` and `sshd` service directories were present, but the services needed to be enabled for boot.

DHCP was enabled with:

```bash
ln -s /etc/sv/dhcpcd /etc/runit/runsvdir/default/
```

SSH was enabled with:

```bash
ln -s /etc/sv/sshd /etc/runit/runsvdir/default/
```

Following independent startup, both networking and SSH functionality were verified.

## 10. ARM64 UEFI Bootloader

The required GRUB packages were installed:

```bash
xbps-install -S grub-arm64-efi
```

Seven packages were installed, including GRUB and `efibootmgr`.

GRUB was written to the EFI System Partition using the ARM64 removable boot path:

```bash
grub-install \
  --target=arm64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=VoidSkorp \
  --removable \
  --no-nvram
```

The operation completed without errors.

GRUB configuration was generated using:

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

GRUB detected:

```text
/boot/vmlinux-6.18.63_1
/boot/initramfs-6.18.63_1.img
```

The EFI fallback bootloader was verified at:

```text
/boot/efi/EFI/BOOT/BOOTAA64.EFI
```

After exiting the chroot, the mounted installation filesystems were unmounted and the live system was shut down.

The Void Linux ISO was detached from the UTM virtual machine.

### Independent boot result

**Successful.**

VoidSkorp booted directly from the installed virtual disk and displayed:

```text
Void 6.18.63_1 (voidskorp) (tty1)

voidskorp login:
```

Root login succeeded using the password configured during installation.

This confirmed that VoidSkorp no longer depended on the live ISO.

## 11. Remote Administration Through SSH

SSH access was established from EagleEye11 over the Burrow network.

### Network topology

```text
EagleEye11
    |
    | TCP 2222
    v
CyberSkorp10
<redacted>
    |
    | UTM / QEMU port forwarding
    v
VoidSkorp
<redacted>:22
    |
    v
OpenSSH server
```

### UTM forwarding configuration

| Setting | Value |
|---|---|
| Protocol | TCP |
| Host address | `<redacted>` |
| Host port | `2222` |
| Guest address | `<redacted>` |
| Guest port | `22` |

The live system was initially accessed using its `anon` account.

After the permanent installation booted, SSH was verified to be listening on port 22, but the host-side forwarded port intermittently refused connections.

A fresh VM startup eventually restored the forwarded port without changes to the rule.

The working host-side connection was confirmed with:

```bash
nc -vz <redacted> 2222
```

A successful TCP connection was reported.

### SSH host-key changes

SSH host-key warnings occurred when the live environment restarted and when switching to the installed system.

The presented fingerprints were checked against the corresponding device-side public host keys before updating EagleEye11's `known_hosts` file.

### Dedicated remote user

A regular account was created:

```bash
useradd -m -G wheel -s /bin/bash <redacted>
passwd <redacted>
```

Root password login over SSH was not used.

The successful connection command became:

```bash
ssh -p 2222 <redacted>@<redacted>
```

Result:

```text
[<redacted>@voidskorp ~]$
```

### Administrative privileges

The `wheel` group was granted password-protected sudo privileges through a dedicated sudoers configuration:

```text
%wheel ALL=(ALL:ALL) ALL
```

The configuration was accepted by `visudo`.

Administrative access was verified with:

```bash
sudo -v
```

The command completed successfully.

**Final result:** VoidSkorp can be administered remotely from EagleEye11 using the `<redacted>` account, with sudo available for privileged operations.

## 12. Problems and Resolutions

| Problem | Resolution |
|---|---|
| Developer Mode missing from iOS | Revealed using `idevicedevmodectl` |
| JIT access not persistent | Relaunched UTM through StikDebug as needed |
| iOS memory-pressure warnings | Closed unnecessary apps; kept VM foregrounded |
| ARM64 live image lacked automated installer | Used manual XBPS installation |
| Incorrect XBPS repository path | Added `/current/aarch64` |
| Initial filesystem formatting targeted EFI partition | Canceled before overwrite; formatted correct root partition |
| SSH session lost after VM interruption | Rebooted and re-established forwarding |
| SSH host key changed | Verified fingerprint before updating trusted keys |
| Port forwarding intermittently refused connections | Verified configuration and restarted VM |
| Root password authentication unavailable over SSH | Created dedicated `<redacted>` user |
| `<redacted>` initially lacked sudo privileges | Configured password-protected `wheel` sudo access |

## 13. Verified Results

The following were demonstrated during the experiment:

- Void Linux ARM64 booted inside UTM on CyberSkorp10.
- A permanent Linux root filesystem was installed on the virtual disk.
- GRUB successfully booted the installed Linux kernel.
- The system reached a login prompt without the live ISO.
- Root login succeeded.
- DHCP networking worked.
- SSH connections from EagleEye11 succeeded.
- A dedicated non-root user was created.
- Password-protected sudo access was verified.
- No jailbreak was required.

### Not yet established

- Reliable long-duration VM operation under iOS memory pressure
- Persistent JIT authorization across application restarts
- Quantitative JIT performance improvements
- Reliable background VM operation
- Automatic recovery of UTM port forwarding after every restart
- Performance under sustained CPU or storage workloads
- Practical Docker/container support inside this guest
- Graphical desktop performance

## 14. Future Experiments

Recommended future work:

1. **Stability testing:** Measure memory pressure and VM uptime under realistic workloads.
2. **SSH reliability:** Test connectivity across clean guest restarts and UTM relaunches.
3. **System maintenance:** Configure package updates, locale, timezone, and administrative conveniences.
4. **Network integration:** Consider a stable host-side IP reservation and SSH key authentication.
5. **JIT verification:** Test a workload that distinguishes accelerated execution from interpreter-only operation.
6. **Containers:** Investigate Linux namespace and container support within UTM's emulated environment.
7. **Kernarium research:** Compare the architecture and performance of User-mode Linux on iOS with the existing UTM setup.

## 15. Lessons Learned

Operation VoidSkorp established several useful technical lessons.

**A full Linux guest is achievable on older iPhone hardware.** The iPhone 11 Pro successfully ran an ARM64 Linux kernel and userspace under QEMU emulation.

**Resource availability matters more than guest memory alone.** The Linux guest reported modest RAM usage, but UTM's host-side overhead and iOS memory management were significant constraints.

**Persistent installation and reliable execution are separate challenges.** Disk configuration, bootloader installation, networking, and SSH can all be correct while iOS application lifecycle behavior remains a limiting factor.

**Remote administration is essential.** Moving from UTM's touchscreen terminal to SSH substantially improved the installation workflow.

**A live Linux environment can serve as a recovery platform.** The persistent installation survived interrupted sessions, and configuration could resume after remounting the filesystems and entering the chroot.

## 16. Final Assessment

**Operation VoidSkorp achieved its primary objective.**

CyberSkorp10 now hosts a persistent, independently bootable Void Linux ARM64 installation, with functioning networking and remote administrative access.

The experiment expands CyberSkorp10's role in the Burrow without replacing its original operating system.

The most meaningful achievement is not simply that Linux booted on an iPhone, but that an older mobile device now provides an additional, remotely manageable Linux environment for experimentation and education.

The next phase should prioritize reliability, performance characterization, and useful workloads rather than additional installation complexity.

---

**The Burrow Lab Journal**<br>
**Operation:** VoidSkorp<br>
**Classification:** Legacy Hardware / Linux / Virtualization / iOS Developer Tooling<br>
**Outcome:** SUCCESS — Core installation and remote administration verified<br>
**Suggested repository filename:** `2026-11-13-operation-voidskorp.md`
