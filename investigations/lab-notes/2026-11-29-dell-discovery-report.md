# Dell Discovery — Lab Report
## From alternate boot to a persistent, remotely administrable legacy workstation

**Project:** Joe’s Dell / Burrow hardware rehabilitation<br>
**Discovery window:** Overnight November 29–30, 2026, through November 30, 2026 (EST)<br>
**Major milestone:** November 30, 2026, 14:51 EST — remote access restored automatically after reboot<br>
**Status:** Operational; selected follow-up checks remain open<br>
**Additional hardware expenditure:** $0<br>
**Preservation boundary:** Retain Joe’s original internal HDD and Windows installation; no internal installation, repartitioning, password reset, or deliberate writes to the original disk<br>
**Node name:** Joe’s Dell (working inventory name; permanent name not yet chosen)<br>

---

## 1. Executive summary and origin story

The project began with a realization: Joe’s Dell Inspiron 1440 had been sitting on the side desk since before the CyberCirqurity Tour. Its original Windows login was inaccessible, but that did not prevent an independent operating system from booting on the hardware. The laptop was inherited from Joe, the owner’s late brother. Preserving his original computing environment was a central consideration.

Instead of attempting password recovery or replacing the original Windows installation, the investigation began with the Burrow’s existing portable operating systems. VAPOR (Tails) booted successfully from USB, whereas FantaStick (Parrot) and EnthusiaStick (Ubuntu Studio) were absent from the Dell's F12 boot menu. This prompted a wider exploration of lightweight operating systems, storage formats, and firmware compatibility.

The breakthrough came from rediscovering optical media. Using the Apple SuperDrive connected to EagleEye11 (EE11) and an existing blank CD-R, BookwormPup32 was burned and booted on the Dell. Puppy loaded its filesystem into RAM, and the machine continued running even after the CD was physically ejected. The first entry in the Burrow Optical Library was born.

The following day, Puppy became a forensic-style diagnostic environment for comparing USB transport drivers, partition tables, and MBR boot code. It was then given persistence through an ext4 save file residing on the exFAT SKORPVAULT partition of SKORPDRIVE. Tailscale, OpenSSH, password-protected sudo, and an automatic service startup script transformed the live session into an independently bootable, remotely administrable Burrow workstation.

All four core machines established key-authenticated SSH connections before reboot. K1t3 subsequently reconnected after a reboot without manually starting either service or reauthenticating Tailscale.

**Result:** A legacy laptop gained a modern Linux environment without a new hardware purchase or an installation onto Joe’s original HDD.

### Evidence and scope

This revision restores the missing history of the uploaded partial report using the full conversation, photographs/screenshots as discussed in the thread, user-posted terminal output, and the live Google Sheets inventory read performed during the project. The distro matrix additionally incorporates project documentation checked during this revision. Exact disk-image hashes, full hardware dumps, elapsed boot times and before/after internal-HDD hashes were not recorded. Proposed commands are distinguished from observed outcomes where the conversation does not establish execution. The initial realization was described by the user as occurring after midnight; exact start time is not established, and displayed conversation timestamps do not fully agree with that recollection.

No new machine or inventory changes were performed in preparing this report.

---

## 2. Hardware reconnaissance

| Component | Recorded configuration / result |
| --- | --- |
| Model | Dell Inspiron 1440, regulatory model PP42L; 2009-era hardware |
| CPU | Intel Pentium T4400, 2.20 GHz; 2 cores / 2 threads, 1 MB L2 |
| CPU architecture | x86-64 capable; Puppy session reports i686 (32-bit) |
| Instruction limitations | No AVX/AVX2 or SSE4.2; no hardware virtualization reported |
| RAM | 4 GB DDR2; approximately 3.8 GiB usable |
| Graphics | Intel Mobile 4 Series integrated graphics; 1366 × 768 desktop observed |
| Firmware | Legacy BIOS; F12 one-time boot menu |
| Internal HDD | Nominal 320 GB; Linux reports 298.1 GiB |
| Internal partitions | `sda1` ~39.2 MiB FAT, `sda2` ~14.6 GiB NTFS, `sda3` ~283.4 GiB NTFS |
| Wireless | Broadcom BCM4312 802.11b/g; successful connectivity under Tails, Puppy Wi-Fi not established |
| Wired network | Realtek RTL810xE Fast Ethernet; Puppy connectivity confirmed |
| USB | USB 2.0; modern USB 3.0 media negotiate 480 Mb/s under Puppy |
| Optical drive | Functional CD-R boot and ejection confirmed; DVD boot and writing not tested on Dell |
| Touchpad and speakers | User confirmed both working |
| Built-in keyboard | Some keys stick or require extra effort; external USB keyboard used |
| Battery | Endurance not tested |

The installed Windows version was not independently verified in the lab record. Windows 7 was discussed as a period-appropriate separate portable OS, not as a proven identification of the original installation.

## 3. First alternate-boot experiments — VAPOR, FantaStick, EnthusiaStick

The initial approach was to use the F12 boot menu rather than modify BIOS settings or the internal drive.

1. Insert an existing portable operating-system USB.
2. Power on the Dell and press F12.
3. Select USB Storage Device if offered.
4. Avoid mounting or changing the internal HDD.

### VAPOR (Tails 7.17) — PASS

VAPOR booted the Dell successfully in legacy BIOS mode. Hardware reconnaissance used `lscpu`, `free -h`, `lspci`, and the `/sys/firmware/efi` check discussed in the thread. The desktop, keyboard, graphics and network operated. The user provided screenshots showing Wi-Fi connectivity, Tor/Tor Browser operation, and unlocked encrypted Persistent Storage. This demonstrated that the Dell can run a modern 64-bit live OS and that legacy USB boot works with at least one drive.

### FantaStick (Parrot 7.3) — direct boot NOT AVAILABLE

FantaStick was absent from the F12 boot menu in both USB ports. No Parrot kernel or userspace was reached; this is not a demonstrated OS/CPU incompatibility. The drive was later recognized under Puppy Linux.

### EnthusiaStick (Ubuntu Studio) — direct boot NOT AVAILABLE

EnthusiaStick exhibited the same firmware-menu behavior. Its Linux runtime was not tested on the Dell. The later raw-sector comparison revealed the same absence of conventional MBR bootstrap code found on FantaStick.

The initial USB 3.0-controller hypothesis was reasonable but not conclusive. The later diagnostics separated USB hardware recognition from the bootloader requirement (section 6).

---

## 4. Distro discovery — compatibility and boot-media reference

**This is an exploration catalog, not a deployment plan.** The owner identified SparkyLinux as a strong experimental candidate, expressed particular interest in optical booting, and did not commit to buying a USB stick, DVD pack, or SSD.

### Interpretation

- **PASS** = actually booted on this Dell; **NOT LISTED** = current device absent from firmware boot menu; **candidate** = untested, compatibility assessed from published requirements/architecture.
- CD-R capacity: nominal 700 MB (verify actual disc and image bytes); single-layer DVD-R: nominal 4.7 GB. An ISO that fits does not necessarily boot; optical El Torito/legacy BIOS support and CPU compatibility still matter.
- USB live media and a full external installation are different. A 16 GB USB can carry many installer/live images but is not automatically adequate for a persistent/full installation. A USB 3.x drive can operate at USB 2.0 speeds; firmware recognition remains device-dependent.
- A candidate requiring x86-64-v2 or later, SSE4.2, AVX or AVX2 is not compatible with this CPU as configured; confirm exact edition/ISA. Published minimum RAM is not a performance guarantee. Broadcom firmware, i915/graphics and browser compatibility require testing separately.
- Sizes are approximate publisher-listed decimal values unless stated otherwise; check the exact downloaded edition, checksum/signature and boot support before writing media. For an optical live test, there is no obligation to install the OS.
- No candidate was installed to the internal HDD. Any future installation target would have to be explicitly chosen and external.

### Primary distribution and platform comparison

| OS / edition explored | Dell assessment | Approx. image | CD-R | DVD-R | USB / external installation | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Tails 7.17 / VAPOR | **PASS** | multi-GB | No | Yes, separate optical ISO if offered; no USB-style persistence | **Existing USB confirmed** | Tor and encrypted persistent storage worked; no internal install. [1] |
| BookwormPup32 23.12 (2026-11-01) | **PASS** | 639.6 MB | **Yes, confirmed** | Yes in principle | Live USB possible; save file on separate USB confirmed | Debian Bookworm-based i686 build; kernel 6.1.190; RAM-resident base; Xorg workaround required. [2] |
| Other Puppy editions (e.g., S15Pup32) | Promising; untested | S15Pup32 example 542.1 MB; many 64-bit editions larger | Yes for selected small builds | Yes if image fits | Live/frugal USB; persistence varies | Check exact build; do not assume all BookwormPup64 images fit CD-R. [2] |
| SparkyLinux 8.4 LXQt | Strong candidate; untested | 2.3 GB | No | Yes | BIOS-compatible live/installer USB; external target if installing | Explicit BIOS and optical support; 64-bit LXQt. [3] |
| SparkyLinux 8.4 XFCE | Strong candidate; untested | 2.1 GB | No | Yes | Live/installer USB | More conventional desktop; assess idle RAM and GPU. [3] |
| SparkyLinux 8.4 MinimalGUI | Strong candidate; untested | 1.6 GB (amd64) | No for cited build | Yes | Live/installer USB | Openbox-based minimal GUI; i686-pae editions also listed. [3] |
| SparkyLinux MinimalCLI | Promising for CLI; untested | Edition-dependent | Only if chosen ISO fits | Yes | Live/installer USB | Stable amd64 and i686-pae editions available; check exact size before burning. [3] |
| SparkyLinux 2026.09 MinimalGUI | Experimental alternative; untested | 1.9 GB (`labwc`) | No | Yes | Live/installer USB | Semi-rolling; cited ISO uses labwc/Wayland rather than assuming all MinimalGUI builds use Openbox. Old Intel graphics compatibility needs testing. [3] |
| antiX 26.1 Full x64 | Strong lightweight candidate; untested | ~2.2 GB | No | Yes | Persistent live USB or external installation | Debian Stable-based, systemd-free; 32-/64-bit editions. [4] |
| antiX 26.1 Core x64 / x86 | Promising; untested | ~660 MB | **Yes, nominally** | Yes | Live/installer USB | Additional discovery: Core fits a standard CD-R in principle; no complete desktop out of the box; confirm exact image. [4] |
| MX Linux 25.3 Fluxbox x64 | Strong candidate; untested | 2.3 GB | No | Yes | Live USB with persistence or external installation | Mature Debian-based lightweight desktop; check exact legacy boot and CPU support. [5] |
| Debian 13 LXQt / minimal + Openbox | Promising; untested | netinst CD; full live images larger | Yes for suitable netinst image, if exact size fits | Yes | Hybrid installer USB; external SSD/full install | netinst is an installer, not a ready-to-use LXQt live CD. Select an external target; internet may be needed. [6] |
| Tiny Core Linux (Core/TinyCore/CorePlus; 64-bit variant available) | Promising minimal experiment; untested | Tens of MB; CorePlus larger | **Yes** | Yes | Live/frugal USB | RAM-oriented, modular, very small; networking/firmware and app extensions require deliberate configuration. [7] |
| Alpine Linux Standard | Promising CLI/network research; untested | Standard x86_64 release example ~352 MiB | **Yes** | Yes | Bootable USB; diskless/persistent external setup possible | musl/BusyBox and OpenRC; lean, not a turnkey desktop; verify Wi-Fi and current ISA. [8] |
| Insanely Small Linux (ISL) 2.0 x64 | Experimental; untested | 6.6 MB | **Yes, ideal optical experiment** | Yes | USB only if ISO is hybrid or another boot arrangement is constructed | Custom kernel 7.0.3, ISOLINUX El Torito, static BusyBox, custom shell/login. Stripped drivers, CPU flags, SSH, network and persistence support unverified. Older 32-bit 1.6 also exists. Test in isolated QEMU first. [9] |
| kazamOS | Meets reported CPU/RAM minimums on paper; untested | ~3 GB | No | Yes if BIOS-bootable | USB installer/live if supported; external target | Debian-based Windows-transition-oriented customized desktop, apparently XFCE; early-stage developer project, not recommended by its author as a daily driver. Legacy BIOS support not confirmed. [10] |
| Venom Linux (XFCE SysV x86_64 image) | Marginal for maintenance; untested | 2.4 GB | No for cited XFCE ISO | Yes | Installer USB; external SSD for full installation | Independent source-based rolling distribution; scratchpkg, non-systemd init choices. Handbook calls for x86-64, 4 GB RAM and 100 GB storage; build times on dual-core Pentium a concern. Optical installer support documented; exact legacy configuration still untested. [11] |
| Parrot 7.3 / FantaStick | **NOT LISTED**; runtime untested | Existing full USB install | No for normal current image | Image-dependent, likely DVD or larger | Existing stick not legacy-bootable conventionally; fresh BIOS-compatible media or bridge could be evaluated | GPT/LUKS; MBR bootstrap empty, no BIOS boot partition observed. Standard x86-64 package compatibility conditional; avoid CPU-optimized x86-64-v3 variants. [12] |
| Ubuntu Studio / EnthusiaStick | **NOT LISTED**; runtime untested | Existing full USB install; large ISO | No | Current image may exceed DVD-R; check | BIOS-compatible live installer on USB and external install if desired | Current stick MBR bootstrap empty; desktop/multimedia overhead may be excessive. No modifications to existing vessel. [13] |
| Windows 7 SP1 x64 via Hasleo WinToUSB | Period-appropriate experiment; untested | Edition-dependent installer ISO | No | Installer DVD generally fits; not a portable Windows runtime | Dedicated external SSD, MBR BIOS configuration, Legacy install mode | Hasleo explicitly supports Windows 7 portable installations and recommends USB 2.0 for Windows 7. Requires genuine ISO, appropriate drivers/license and isolated/offline operation due to end of security support. [14] |

### Other Burrow portable systems mentioned

| System | Dell compatibility / method |
| --- | --- |
| InterGenOS (Gauge) | Untested; confirm CPU requirements and legacy bootloader before testing existing USB. |
| PQS Deepin (Quick) | Untested; existing external SSD/USB; modern desktop resource demands and EFI boot configuration may be obstacles. |
| PQS EndeavourOS (Prof. Silver) | Untested; external SSD/USB; verify x86-64 ISA baseline and legacy bootloader, do not infer compatibility from other Arch systems. |
| TWIGGY-AI | Current build not suitable for this Dell: EFI-oriented boot and modern CPU requirements (including AVX2 in the existing build context). No successful test on Dell. |

### Distro-specific discovery notes

- **SparkyLinux:** Particularly compelling because the project explicitly supports legacy BIOS, optical media and older systems. Its stable 8.4 series offered LXQt, XFCE, MinimalGUI and MinimalCLI options; the minimum requirements page lists very low RAM thresholds for lightweight environments. The user called Sparky a strong candidate, at least as an experiment. No Sparky media were burned during this phase.
- **Insanely Small Linux:** A kernel/bootloader learning project, not a mature workstation. The developer advertises a 5 MB milestone; the v2.0 ISO download is 6.6 MB. The deliberate use of ISOLINUX/El Torito makes an optical test especially appealing. Actual hardware and feature support are unknown.
- **kazamOS:** Windows-like desktop familiarity was attractive given the age of the Dell; its name also amused the Burrow because of Kazm. Early maturity and unverified boot support argue for a disposable test.
- **Venom Linux:** Source-based package management (scratchpkg) offers a learning path into compiler flags, custom packages, alternative init systems and Linux assembly. The 4 GB RAM is merely the handbook minimum; compiling heavy packages over USB 2.0 could be impractical. QEMU on K1t3 or a separate external SSD was discussed, not committed to.
- **Windows 7 To Go:** Hasleo support contradicted the initial assumption that Windows 7 could not be used as a portable Windows environment. A dedicated external SSD was discussed, not purchased. USB 2.0 is advantageous for native Windows 7 USB support. Keep this historical OS off the regular network.
- **Plop Boot Manager / custom GRUB optical bridge:** Not operating systems, but relevant to the USB mystery. Plop has its own USB driver and can start from CD; it might help separate firmware USB detection from drive behavior. It does not magically give a UEFI-only USB a legacy bootstrap. A BIOS-compatible GRUB CD could potentially load a compatible kernel/initramfs and then hand off to USB root storage; LUKS, root identifiers, firmware and initramfs must be accommodated. Neither bridge has been tested. [15]

### Physical media and price exploration

Existing equipment: blank CD-Rs and an Apple SuperDrive connected to EE11. DVD-R availability at home was uncertain. An earlier Walmart online comparison recorded one 16 GB USB at $3.88, a three-pack at $10.88, ten Maxell DVD-Rs at $7.20, ten Verbatim DVD-Rs at $12.15, and ten DVD+RWs at $16.99. These are historical conversation-reported online examples, not verified local shelf prices or present offers; no purchase occurred.

A 16 GB USB drive may be suitable for reusable live testing; a dedicated external SSD can be preferable for frequent writes or source-based/full Windows/Linux installations. No media purchase or permanent distro selection is implied.

---

## 5. Optical boot breakthrough — the Burrow Optical Library

### Media preparation

The owner connected the Apple SuperDrive to EE11 and inserted a blank CD-R. The selected file was `BookwormPup32-23.12-261101.iso` (November 1, 2026; 639.6 MB), from the Puppy release repository [2]. The conversation offered Finder's **Burn Disk Image to Disc** or the following Terminal command; the exact method/burn speed actually used was not reported.

```sh
hdiutil burn -verifyburn ~/Downloads/BookwormPup32-23.12-261101.iso
```

The image must be burned as a bootable disk image, not simply copied as a file onto a data disc. The Dell's successful optical boot establishes that a usable disc was created. The publisher SHA-256 is available on the download page, but no local hash verification is recorded.

### First boot and RAM-resident operation

The Dell booted from the CD. The observed kernel was Linux 6.1.190; boot output reported copying `puppy_dpupbw32_23.12.sfs` to RAM. The desktop launched at native resolution. The user operated the touchpad and confirmed the speakers. The wired connection worked and the inventory later recorded `<redacted>`.

The initial session state:

```text
PUPMODE=5
PDEV1='sr0'
DEV1FS='iso9660'
PUPSAVE=''
PMEDIA='cd'
PUNIONFS='overlay'
```

`cat /proc/swaps` showed `/dev/zram0` (~3.7 GiB), with no swap used in the observed session. No disk-based swap was shown.

| Preliminary observation | Tails 7.17 | Puppy live |
| --- | --- | --- |
| Usable RAM | 3.8 GiB | 3.8 GiB |
| Used RAM (conversation-reported snapshots) | ~2.4 GiB | ~1.1 GiB |
| Available RAM (reported) | ~1.4 GiB | ~2.7 GiB |
| Swap used (reported) | ~1.2 GiB | 0 B |

These are not controlled benchmarks: the Tails session included Tor/browser activity, and Linux's used/available/cache accounting varies. The observed Puppy footprint was nevertheless encouraging.

### Independent runtime demonstration

The command proposed and tested was:

```sh
eject /dev/sr0
```

The user physically removed the disc, then launched Calculator successfully. The desktop and newly launched program remained functional. The recorded system monitor showed about 1.16 GiB RAM in use, 5% CPU and no swap use. This confirms the demonstrated runtime did not need the disc for that application. It does not establish that every optional component can load after ejection, or that the behavior is identical in every later persistence session.

The user paused at approximately 02:45 on November 30 after declaring the first phase of Dell Discovery complete.

---

## 6. USB diagnostics — separating firmware, hardware and bootstrap

The user resumed with Puppy and plugged in FantaStick, then VAPOR and EnthusiaStick for comparison. No mounting, unlocking, partitioning or repair of these drives was required.

### Read-only commands

The device name was checked each time before reading the target. In the observed sessions it was `/dev/sdb`.

```sh
lsblk -o NAME,SIZE,TRAN,FSTYPE,MOUNTPOINT
lsusb -t
fdisk -l /dev/sdb
od -Ax -tx1 -N 512 /dev/sdb
```

`od` reads only the first 512 bytes. Its `*` marks repeated identical output lines; it is not an error.

| Finding | VAPOR | FantaStick | EnthusiaStick |
| --- | --- | --- | --- |
| Capacity | 28.9 GiB | 57.3 GiB | 57.3 GiB |
| Partition table | GPT | GPT | GPT |
| Protective MBR | Present | Present | Present |
| FAT boot partition | ~8 GiB | 300 MiB | ~1 GiB |
| Remaining data filesystem | LUKS | LUKS | ext4 |
| USB transport driver | `usb-storage` | `uas` | `uas` |
| Negotiated speed | 480 Mb/s | 480 Mb/s | 480 Mb/s |
| Conventional MBR boot code | Present | All zeros in code area | All zeros in code area |
| End-of-sector signature | `55 aa` | `55 aa` | `55 aa` |
| Linux detection | PASS | PASS | PASS |
| F12 boot outcome | PASS | Not listed | Not listed |

VAPOR's sector contained x86 instructions beginning `33 c0 fa 8e d8...` and boot error strings including `Missing OS`, `Multiple active partitions`, and `Disk error`. The other two sectors had zero-filled bootstrap regions and retained partition/signature data. No full raw dumps or sector hashes were saved in the report.

**Conclusions:** USB 3.0 storage is usable on the Dell after Linux takes over, and GPT alone is not the obstacle (VAPOR proves this). Both failed devices lack a conventional executable MBR bootstrap, a strong indicator that their existing installations are UEFI-oriented; FantaStick had no listed dedicated BIOS boot partition. A legacy BIOS cannot directly execute a missing bootstrap. UAS versus BOT differences may additionally affect firmware enumeration, but the cause of absence from F12 remains unproven. Do not conflate Linux-selected USB drivers with BIOS protocol support, or infer that all USB 3.0 drives fail. No portable installations were changed.

---

## 7. Persistence — SKORPVAULT

The user proposed creating a Puppy save file on the existing SKORPVAULT partition instead of purchasing new storage. SKORPDRIVE is the physical 1 TB external disk, with multiple partitions; SKORPVAULT is its approximately 350 GB decimal / 326 GiB exFAT partition.

| Observed device | Size | Filesystem / label |
| --- | --- | --- |
| `sdb` | 931.5 GiB | Physical external SKORPDRIVE |
| `sdb1` | 200 MiB | FAT / EFI |
| `sdb2` | 326 GiB | exFAT / SKORPVAULT |
| `sdb3` | 605.1 GiB | FAT / SKORPDRIVE |

Read-only discovery:

```sh
lsblk -o NAME,SIZE,TRAN,FSTYPE,LABEL,MOUNTPOINT
probepart -m
grep -in exfat /usr/sbin/shutdownconfig
```

The installed `shutdownconfig` included exFAT in candidate detection and save-filesystem handling (observed lines 178 and 738). The shutdown wizard listed SKORPVAULT as eligible, although it recommended the larger SKORPDRIVE FAT partition. Upstream script inspection during the conversation suggested the preference was for larger total eligible partitions rather than more available space; local exact implementation was not fully audited. The selected exFAT host avoids FAT32's 4 GiB individual file-size ceiling. A save **file**, not a save directory, was appropriate for preserving Linux filesystem semantics inside a non-POSIX host filesystem.

### Creation and first test

```sh
echo "Dell Discovery - SKORPVAULT persistence test" > /root/persistence-test.txt
```

Puppy's normal first-shutdown wizard was used with the following confirmed choices:

| Setting | Value |
| --- | --- |
| Target | `sdb2` SKORPVAULT |
| Outer filesystem | exFAT |
| Save type | File |
| Inner filesystem | ext4 |
| Size | 1024 MB (1 GiB nominal) |
| Suffix | `dell` |
| Filename | `/dpupbw32save-dell.4fs` |
| Encryption | None |

No formatting or repartitioning. Keep the external disk attached until shutdown completes. After booting the CD again with SKORPDRIVE attached, the user verified the test marker, `PUPSTATE` and `df -h /`. The marker survived, the external save was loaded, and root union storage initially reported ~975 MiB usable, ~4.7 MiB used and ~955 MiB available.

```text
PUPMODE=12
PUPSAVE='sdb2,exfat,/dpupbw32save-dell.4fs'
RW_LAYER='/pup_rw'
SAVE_LAYER='/pup_rw'
PUP_HOME='/mnt/dev_save'
```

PUPMODE 12 uses the persistent writable layer directly. The external disk cannot be unplugged during that session. The architecture separates the read-only base image from personalized changes:

```text
Dell legacy BIOS
       |
       v
Bootable Puppy CD-R --> compressed base filesystem loaded into RAM
                                  |
                                  v
                         overlay / unionfs
                                  |
                   persistent ext4 save file
                                  |
                   SKORPVAULT (exFAT partition)
                                  |
                   SKORPDRIVE external physical disk

Original internal Windows HDD: not selected as OS or persistence target.
```

Migration prospect: copy the save file while Puppy is shut down to another appropriate writable USB partition, then test normal CD boot and discovery. A CD plus USB save file does not imply the USB itself is bootable. For USB-only boot, create an independent legacy-compatible Puppy boot arrangement and validate it separately. Avoid duplicate profiles with the same Tailscale identity running simultaneously; retain an offline backup and verify the copy before retiring the original. The save file contains credentials and is unencrypted.

---

## 8. Tailscale and the graphics failure

The user chose to establish persistent remote access. Puppy is a 32-bit i386/i686 userland without systemd; Tailscale was installed via official static 386 binaries instead of relying on systemd.

The installation commands provided were:

```sh
uname -m
dpkg --print-architecture
modprobe tun
ls -l /dev/net/tun
df -h /

cd /tmp
wget https://pkgs.tailscale.com/stable/tailscale_1.104.7_386.tgz
tar -xzf tailscale_1.104.7_386.tgz
cd tailscale_1.104.7_386
install -m 755 tailscale tailscaled /usr/local/bin/
tailscale version

mkdir -p /var/lib/tailscale /var/run/tailscale
chmod 700 /var/lib/tailscale
nohup tailscaled --state=/var/lib/tailscale/tailscaled.state \
    > /tmp/tailscaled.log 2>&1 &
tailscale up
```

The version above is the build specified in the conversation; the exact `tailscale version` output was not retained. Installation and enrollment succeeded.

### Browser crash and workaround

When attempting authentication in the Dell's browser, the X desktop terminated to the root console. Linux itself remained running. Tailscale authentication was completed without requiring the local browser (the provided authorization URL could be opened on another trusted device; the exact device used was not reported).

Diagnostics:

```sh
tailscale status
tailscale ip -4
tail -40 /var/log/Xorg.0.log
dmesg | grep -Ei 'oom|out of memory|segfault|i915|gpu|killed process' | tail -30
free -h
df -h /
```

The Dell joined the Tailnet at `<redacted>`. Xorg reported:

```text
Fatal server error:
(EE) GLSL compile failure
(EE) Server terminated with error (1).
```

Available RAM was ~2.7 GiB, swap use zero, persistent storage available ~874 MiB. No OOM evidence in the provided kernel excerpt. The suspected failure was Glamor shader compilation on older Intel graphics.

The original `/etc/X11/xorg.conf` had a commented `Driver "vesa"` line; Xorg selected its driver automatically. The first `sed` pattern targeting `#card0driver` did not match. The configuration was backed up and corrected with the matching pattern:

```sh
cp /etc/X11/xorg.conf /etc/X11/xorg.conf.bak
sed -i '/"vesa"/c\    Driver "modesetting"' /etc/X11/xorg.conf
sed -i '/Driver "modesetting"/a\    Option "AccelMethod" "none"' /etc/X11/xorg.conf
grep -A 8 'Section "Device"' /etc/X11/xorg.conf
xwin
```

Effective intended settings in `Section "Device"`:

```text
Driver "modesetting"
Option "AccelMethod" "none"
```

The browser (Pale Moon) subsequently displayed a webpage without immediately crashing; the monitor showed ~1.35 GiB used and no swap. The workaround trades GPU acceleration for stability. It was confirmed in-session; the browser was not explicitly retested after the final reboot. To undo if needed, restore the backed-up xorg.conf from the local console.

---

## 9. OpenSSH, authorization, connection reset and administrative access

### Package installation

The APT simulation proposed only `openssh-server`, `openssh-sftp-server` and `runit-helper`, with zero upgrades and zero removals. Installation was performed after suppressing automatic Debian service startup using a temporary `policy-rc.d` if one did not exist.

```sh
apt update
apt-get -s install --no-install-recommends openssh-server

if [ ! -e /usr/sbin/policy-rc.d ]; then
  printf '#!/bin/sh\nexit 101\n' > /usr/sbin/policy-rc.d
  chmod +x /usr/sbin/policy-rc.d
  TEMP_POLICY=yes
fi
apt-get install --no-install-recommends openssh-server
sshd -V
pgrep -a sshd
df -h /
[ "$TEMP_POLICY" = yes ] && rm /usr/sbin/policy-rc.d
```

These are the instructed commands; cleanup was recommended in the same shell that set `TEMP_POLICY`. No final independent check of the policy file was recorded. OpenSSH 9.2 and OpenSSL 3.0.22 were reported; installer `insserv` warnings did not prevent installation. SSH was initially stopped. Space after installation was approximately 611 MiB available.

### Key transfer and account decision

The first attempt assumed a default K1t3 key name, but the actual existing key was `~/.ssh/krypton1t3_burrow.pub`. Taildrop transferred that public key:

```sh
# On K1t3
tailscale file cp ~/.ssh/krypton1t3_burrow.pub <redacted>:
# On Dell as root
tailscale file get /tmp
ssh-keygen -lf /tmp/krypton1t3_burrow.pub
```

The owner requested the simple login `ssh <redacted>@<redacted>`, rather than root or a long command. `id <redacted>` showed that account did not yet exist. To avoid hand-typing a large configuration on the Dell, a setup script was created on K1t3, sent via Taildrop, received on the Dell, and executed with two short commands. The script created a local account/password, installed the existing key, backed up the default SSH configuration and started sshd. The local account password was not recorded.

Relevant script commands (reconstructed from the actual delivered block):

```sh
if ! id <redacted> >/dev/null 2>&1; then
    useradd -m -s /bin/bash <redacted>
    passwd <redacted>
fi
mkdir -p /home/<redacted>/.ssh
cp /tmp/krypton1t3_burrow.pub /home/<redacted>/.ssh/authorized_keys
chown -R <redacted> /home/<redacted>/.ssh
chmod 700 /home/<redacted>/.ssh
chmod 600 /home/<redacted>/.ssh/authorized_keys
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.original
```

The delivered server configuration:

```text
Port 22
ListenAddress <redacted>
PermitRootLogin no
AllowUsers <redacted>
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
UsePAM yes
Subsystem sftp internal-sftp
```

```sh
mkdir -p /run/sshd
ssh-keygen -A
/usr/sbin/sshd -t
/usr/sbin/sshd
```

K1t3's SSH client configuration used the existing private key by filename (private key itself never transferred):

```text
Host <redacted>
    User <redacted>
    IdentityFile ~/.ssh/krypton1t3_burrow
    IdentitiesOnly yes
```

### Connection reset / TCP Wrappers

The first connection failed before authentication:

```text
kex_exchange_identification: read: Connection reset by peer
```

`pgrep -a sshd` confirmed the server was running. The `ss` command was absent; no extra package was installed. The listener PID was stopped locally and debugging was enabled:

```sh
kill 22563   # historical PID only; do not reuse on a new boot
/usr/sbin/sshd -D -e -d
```

A new client attempt yielded `Connection refused by tcp wrapper`. The configuration was updated locally:

```sh
echo 'sshd: <redacted>' >> /etc/hosts.allow
/usr/sbin/sshd
```

This permits TCP Wrapper access from the Tailscale IPv4 CGNAT range, not arbitrary internet sources. The SSH listener remains bound to the Dell's Tailscale address, and public-key/allowed-user rules remain in force. The next K1t3 connection succeeded without a remote password.

### Non-root account and sudo

The remote prompt misleadingly displayed `#`; explicit identity checks verified:

```text
<redacted>
uid=1004(<redacted>) gid=100(users) groups=100(users)
<redacted>
i686
```

`command -v sudo` initially produced nothing; `command -v su` returned `/bin/su`. `su -` failed with `su: must be suid to work properly`. Investigation showed `/bin/su` linked to `/bin/busybox` (resolved `/usr/bin/busybox`). The team did not set the SUID bit on BusyBox, which would affect multiple applets.

Instead, locally as root:

```sh
apt install --no-install-recommends sudo
usermod -aG sudo <redacted>
```

After reconnecting, `sudo whoami` prompted for the <redacted> account password and returned `root`. This established password-protected remote administration without enabling direct SSH root login. No passwordless sudo was configured.

---

## 10. Founding Four — key-only connectivity

| Core machine | DA | Key / transfer | Before reboot | After reboot |
| --- | --- | --- | --- | --- |
| Krypton1t3 (K1t3) | Kazm | `krypton1t3_burrow.pub`, Taildrop | PASS | **PASS** |
| Jynx13 | Echo | New `jynx13_burrow.pub` after DragonOS R2.2 upgrade; Taildrop | PASS | Not individually reported |
| SkorpiOm | Omega | Existing `id_ed25519.pub`, Taildrop | PASS | Not individually reported |
| EagleEye11 (EE11) | Shade | Existing `id_ed25519.pub`, manual clipboard transfer | PASS | Not individually reported |

Jynx13 needed a new key following its DragonOS R2.2 upgrade. An initial `Permission denied (publickey)` was resolved by authorizing the key and configuring the client to use its non-default key filename:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/jynx13_burrow -C "Jynx13-Burrow"
tailscale file cp ~/.ssh/jynx13_burrow.pub <redacted>:
```

Keys were received and appended to the remote `~/.ssh/authorized_keys` (the user `<redacted>` owns this file). Fingerprint verification was advised for each transferred key; complete fingerprint transcripts are not retained. SkorpiOm connectivity was subsequently confirmed by the user.

EE11's macOS installation did not expose a Tailscale CLI. The user selected its default `id_ed25519.pub` from three public keys. The identical filename on SkorpiOm was not a conflict because SSH authenticates the key contents, not the filename. The transfer used:

```sh
# EE11 (macOS)
pbcopy < ~/.ssh/id_ed25519.pub
# In an established <redacted> SSH session on K1t3
cat >> ~/.ssh/authorized_keys
# Paste public key, Enter, Ctrl+D.
ssh-keygen -lf ~/.ssh/authorized_keys
```

`nano` was not installed on Puppy; the append method avoided installing an editor and preserved the existing keys. All four machines then successfully connected with the same command:

```sh
ssh <redacted>@<redacted>
```

The user explicitly reported: “Cool! it works from all 4!!!” The other three machines were not individually retested in the documented post-reboot checkpoint.

---

## 11. Persistent networking startup — custom burrow-remote service

The inspection revealed an empty/comment-only `/etc/rc.d/rc.local`, an executable `/etc/init.d/ssh`, an existing authenticated `/var/lib/tailscale/tailscaled.state`, and ~604 MiB available in the save file.

Because sshd listens only on `<redacted>`, Tailscale must establish the assigned IP before sshd starts. The native Puppy executable `/etc/init.d/` mechanism was chosen; no systemd units or DA startup were configured. The first pasted block began with `sudo -i` and failed to create the service (likely due to the shell transition). No existing listener was disrupted. The corrected installation used `sudo -v` followed by `sudo sh -s` and a quoted heredoc, with the readiness loop in the background so boot would not be blocked.

**Installed `/etc/init.d/burrow-remote` (as delivered in the successful setup block):**

```sh
#!/bin/sh

PATH=/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

case "$1" in
  start)
    mkdir -p /var/run/tailscale /run/sshd
    modprobe tun

    if ! pgrep -x tailscaled >/dev/null; then
      nohup tailscaled \
        --state=/var/lib/tailscale/tailscaled.state \
        > /tmp/tailscaled.log 2>&1 </dev/null &
    fi

    /usr/sbin/sshd -t || exit 1

    (
      for i in $(seq 1 60); do
        if [ "$(tailscale ip -4 2>/dev/null)" = "<redacted>" ]; then
          if [ -f /run/sshd.pid ] &&
             kill -0 "$(cat /run/sshd.pid)" 2>/dev/null; then
            echo "SSH already running"
            exit 0
          fi

          if /usr/sbin/sshd; then
            echo "SSH started successfully"
            exit 0
          fi
        fi
        sleep 2
      done
      echo "SSH startup timed out"
    ) >> /tmp/burrow-remote.log 2>&1 </dev/null &
    ;;

  stop)
    if [ -f /run/sshd.pid ]; then
      kill "$(cat /run/sshd.pid)" 2>/dev/null
    fi
    pkill -TERM -x tailscaled 2>/dev/null
    ;;
esac
```

Installation and verification:

```sh
sh -n /etc/init.d/burrow-remote
chmod 755 /etc/init.d/burrow-remote
chmod -x /etc/init.d/ssh
sync
# Verify from remote account:
ls -l /etc/init.d/burrow-remote /etc/init.d/ssh
sudo /usr/sbin/sshd -t
sudo /etc/init.d/burrow-remote start
cat /tmp/burrow-remote.log
tailscale ip -4
```

Observed: service file 1028 bytes, executable; standard SSH script no longer executable; `SSH already running`; IP unchanged. The original startup script was retained, not removed. The script retries for ~120 seconds; if the address changes or network takes longer, local troubleshooting or a rerun is required. It is not a general-purpose process supervisor; an unexpected daemon exit after startup is not automatically recovered. On a future package upgrade, verify that the stock SSH script remains disabled and the custom service is intact.

---

## 12. Reboot verification — operational checkpoint

The CD was reinserted and SKORPDRIVE remained connected. The reboot procedure was `sudo sync` followed by `sudo reboot`. K1t3 connected again using the normal SSH command without manual daemon startup.


These commands appear in the user’s posted terminal session. They are an evidence record, not a complete setup recipe.

Client prompt and connection:

```console
<redacted>@Krypton1t3:~$ ssh <redacted>@<redacted>
```

Commands entered in the remote session:

```sh
uptime
tailscale status
cat /tmp/burrow-remote.log
cat /etc/rc.d/PUPSTATE
df -h /
```

Selected output, preserving the relevant reported values:

```text
14:51:45 up 6 min,  0 user,  load average: 3.63, 2.12, 0.87

<redacted>    <redacted>   [tailnet account]  linux    -
<redacted>   krypton1t3     [tailnet account]  linux    active; direct <redacted>:51650, tx 7396 rx 5172

SSH started successfully

PUPMODE=12
PDEV1='sr0'
DEV1FS='iso9660'
PUPSFS='sr0,iso9660,/puppy_dpupbw32_23.12.sfs'
PUPSAVE='sdb2,exfat,/dpupbw32save-dell.4fs'
PMEDIA='cd'
ATADRIVES='sda sdb '
ATAOPTICALDRIVES='sr0 '
RW_LAYER='/pup_rw'
SAVE_LAYER='/pup_rw'
PUP_LAYER='/pup_ro2'
PUP_HOME='/mnt/dev_save'
ZDRV='sr0,iso9660,/zdrv_dpupbw32_23.12.sfs'
FDRV='sr0,iso9660,/fdrv_dpupbw32_23.12.sfs'
ADRV='sr0,iso9660,/adrv_dpupbw32_23.12.sfs'
YDRV=''
BDRV='sr0,iso9660,/bdrv_dpupbw32_23.12.sfs'
PSAVEMARK=''
PSAVEPART=''
PSAVEDIR=''
PSUBDIR=''
PUNIONFS='overlay'
DOIMODS='yes'
DOMIBS='no'

Filesystem      Size  Used Avail Use% Mounted on
unionfs         975M  356M  604M  38% /
```

Comments in the posted `PUPSTATE` identify `/mnt/home` as a link to the save-file partition mount. Device names such as `sdb2` are recorded observations from that boot, not permanent hardware identifiers.

The session displays a `#` prompt after connecting as `<redacted>`. Prompt appearance alone does not establish effective user identity or sudo policy. Earlier `id` and `sudo whoami` tests in this conversation confirm the account is unprivileged by default and can elevate with a password.

The key direct evidence is `SSH started successfully`, uptime six minutes, the retained Tailnet IP and `PUPMODE=12` with the expected external save file. The post-reboot load average was 3.63, 2.12, 0.87, worth observing after settling rather than diagnosing from one sample. No new login authorization was required.

## 13. Official Burrow inventory entry

The owner added **Joe's Dell** to the Overview tab of **Burrow_Master_Inventory_2026** (private link: `<redacted>`). A direct read during the conversation confirmed row 7: node name, type Dell Inspiron 1440, role Legacy, Puppy Linux, local IP `<redacted>`, Tailscale IP `<redacted>`, and last check 2026-11-30. Wazuh, Reticulum and MCP Servers were marked `-`. The Notes field was empty in that read.

A recommended Notes entry was drafted, documenting the inherited machine, T4400, 4 GB RAM, original 320 GB HDD, legacy BIOS, CD-booted Puppy, SKORPVAULT persistence, four-node SSH, sudo, service startup, graphics workaround, keyboard issue, VAPOR compatibility and $0 additional cost. The assistant suggested correcting `BookworkPup32` to `BookwormPup32`, specifying the model PP42L and the role `Legacy / Experiment & Research`. It did not edit the sheet; whether the suggested notes and refinements were subsequently entered is unverified.

The owner stated that the Dell will be named when the name organically occurs. No permanent new name or DA was assigned. The owner then paused work to focus on amateur radio study.

## 14. Final state, limitations and follow-up reference

| Check | Status |
| --- | --- |
| VAPOR direct USB boot, Tor and persistent storage | PASS |
| FantaStick / EnthusiaStick direct legacy boot | Not listed; missing conventional MBR bootstrap established |
| All three portable USB drives recognized under Puppy | PASS |
| CD-R / optical boot and RAM-copy operation | PASS |
| CD removed; new application launched | PASS (original live session) |
| Touchpad / speakers / Ethernet | PASS |
| Puppy Wi-Fi | Unconfirmed; Tails Wi-Fi did work |
| Save-file creation and exFAT early-boot discovery | PASS |
| Persistence marker survived reboot | PASS |
| Xorg Glamor workaround and browser | PASS in-session; post-final-reboot test not reported |
| Tailscale enrollment, key-only OpenSSH, sudo | PASS |
| All four core nodes SSH before reboot | PASS, explicitly user-confirmed |
| Automated Tailscale + SSH startup | PASS on final reboot |
| K1t3 SSH after reboot | PASS |
| EE11 / Jynx13 / SkorpiOm individually after reboot | Not documented |
| Internal HDD preservation | No intended changes and observed unmounted; no forensic before/after hash comparison |
| Dedicated USB migration / USB-only Puppy boot | Discussed, not tested |
| Alternative distro tests beyond Tails and Puppy | Not performed |
| Battery endurance, DVD optical boot, USB firmware enumeration root cause | Open |

**Current access:** `ssh <redacted>@<redacted>`; `sudo -i` when administration is needed. Local password and private credentials are not included.

**Operational cautions:** Keep SKORPDRIVE attached throughout PUPMODE 12 sessions and shut down cleanly. The save file is unencrypted and contains SSH host keys and Tailscale identity; safeguard physical copies. Keep original HDD unmounted unless the owner explicitly decides otherwise; consider read-only handling and imaging before any future recovery investigation. Do not treat the confirmed optical boot as a guarantee of all other ISOs. Future tests should use disposable or explicitly identified external media, verify image integrity, check legacy BIOS and CPU compatibility, and avoid overwriting other Burrow vessels. Note that Linux device names (`sda`, `sdb`) may change at every boot.

**Migration / expansion opportunities (optional, not commitments):** Copy the save file offline to a dedicated USB when acquired; retain an offline verified backup; resize the save file if the ~604 MiB free space becomes restrictive; check boot and graphics stability again; test antiX Core or ISL on spare CD-Rs; explore Sparky on DVD-R or BIOS-compatible USB; investigate Plop/GRUB bridge without modifying existing sticks. Treat each as a distinct experiment.

## 15. Distro and technical reference links

These are supplemental external references for the compatibility matrix (checked during this revision), not evidence that a candidate booted successfully on the Dell.

1. Tails 7.17 release: <https://blog.torproject.org/new-release-tails-7_17/>; Tails website and download instructions: <https://tails.net/install/>
2. Puppy: <https://puppylinux.com/>; BookwormPup32 releases: <https://sourceforge.net/projects/pb-gh-releases/files/BookwormPup32_release/>; exact ISO and publisher SHA-256: <https://sourceforge.net/projects/pb-gh-releases/files/BookwormPup32_release/BookwormPup32-23.12-261101.iso/download>; S15Pup32 releases: <https://sourceforge.net/projects/pb-gh-releases/files/S15Pup32_release/>
3. Sparky: <https://wiki.sparkylinux.org/doku.php/minimum_system_requirements>; <https://wiki.sparkylinux.org/doku.php/versions>; <https://dir.sparkylinux.org/download/stable/>; sizes: <https://sourceforge.net/projects/sparkylinux/files/>
4. antiX: <https://antixlinux.com/about/>; <https://antixlinux.com/download/>; <https://robin-antix.codeberg.page/antiX-FAQ/antiX26/>
5. MX Linux: <https://mxlinux.org/>; <https://sourceforge.net/projects/mx-linux/files/Final/Fluxbox/>
6. Debian: <https://www.debian.org/CD/netinst/index.en.html>; <https://www.debian.org/releases/stable/debian-installer/>
7. Tiny Core Linux: <http://tinycorelinux.net/>; <https://wiki.tinycorelinux.net/doku.php?id=wiki%3Ainstall_usb>
8. Alpine: <https://alpinelinux.org/downloads/>; <https://dl-cdn.alpinelinux.org/alpine/latest-stable/releases/x86_64/>
9. ISL: <https://github.com/neo059415-dev/Insanely-Small-Linux>; <https://sourceforge.net/projects/insanely-small-linux/files/>
10. kazamOS: <https://kazamos.gitlab.io/>; <https://sourceforge.net/projects/kazamos/>
11. Venom: <https://venomlinux.org/>; <https://github.com/venomlinux/handbook/blob/master/book/install_from_iso.md>; <https://sourceforge.net/projects/venomlinux/files/ISO/>
12. Parrot: <https://parrotsec.org/>
13. Ubuntu Studio: <https://ubuntustudio.org/>
14. Hasleo portable Windows documentation: <https://www.easyuefi.com/windows-live-usb-creator/windows-live-usb-creator.html>; <https://www.easyuefi.com/wintousb/faq/how-to-use-wintousb-iso-to-usb.html>
15. Plop Boot Manager: <https://www.plop.at/en/bootmanager/full.html>

Additional technical resources: Tailscale static downloads (<https://pkgs.tailscale.com/stable/>), OpenSSH (<https://www.openssh.com/>), and Xorg modesetting driver documentation (<https://www.x.org/releases/current/doc/man/man4/modesetting.4.xhtml>). These are reference links; no new software was installed for this report.

---

**Closing assessment:** Dell Discovery turned an inherited, idle laptop into an optical-booted, RAM-resident, persistent Linux system connected to the Burrow mesh. The meaningful success was preserving Joe's original computing environment while making the hardware useful again. The project remained open to additional distro and hardware experiments, with no permanent naming decision or storage purchase forced.

**Total additional expenditure: $0.**<br>
**Project paused by owner after the November 30 milestone.**
