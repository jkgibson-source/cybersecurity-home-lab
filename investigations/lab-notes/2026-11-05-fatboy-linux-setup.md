# FatBoy Linux setup — November 5, 2026

Goal: internal-drive Linux node. Evilnat 4.90 CEX + Cobra 8.4; NOR PS3 Fat. Owner considers preservation complete; external save backups retained.

## Completed

- Recovery menu Restore PS3 System accepted by owner; initial setup completed as JBird. Internal profiles and data erased. Post-restore software 4.90, free space 44 GB / 74 GB.
- Resize VFLASH/NAND Regions performed; owner reports reboot prompt and reboot.
- NOR Petitboot installation explicitly reported successful; OtherOS boot successful.
- Petitboot kernel: <redacted> ppc64; BusyBox 1.17.3.
- Installer obtained from Evilnat GitLab Petitboot/NOR/dtbImage.ps3.bin; 9,772,164 bytes; SHA256 b35922deb73b7af61540f4a2b76a9790e9c7229cd818aad0246c8c7a0a41c267. Copy to microSD matched download.
- TR1K3Y LilyStrike v1.0.2-img exposes FAT microSD over USB; appears as sda/sda1. No Ethernet available for FatBoy.
- Read-only preview derived from dblsaiko/PS3-OtherOS create_hdd_region.sh confirmed device 3, total 156301488 sectors, last region start 105969856 and length 4194296; proposed new region start 110164160, length 46137320.
- Owner ran `ps3stor_region /dev/ps3stormgr create 3 110164160 46137320 0x1070000002000001`; returned region ID 4.
- After reboot, photograph confirms **ps3dd = 23068660 KiB (approximately 22 GiB)**. ps3da=78150744 KiB; ps3db=52722768; ps3dc=2097148.

## Current state

At Petitboot shell. New OtherOS device /dev/ps3dd is confirmed; no Linux partitions or filesystem created yet. Never format ps3da (whole disk), ps3db (GameOS), ps3dc (cache), or flash devices. Installed distribution, kernel, installer method, and network setup remain to be selected and verified. EE11 internal storage is nearly full; use external storage for large artifacts.

## Partition preparation completed

GPT on /dev/ps3dd: partition 1 sectors 2048–41943039 (41940992 sectors, nearly 20 GiB); partition 2 sectors 41943040–46135295 (4192256 sectors, nearly 2 GiB). Initial accidental 2 GiB root / 20 GiB swap layout was corrected before any OS installation. Parted 2.3 reported a device-size error during recreation; after reboot, kernel and GPT sizes agreed. Final photograph confirms mkfs.ext3 completed on ps3dd1 with label fatboy-root and 5,242,624 4096-byte blocks, and mkswap completed on ps3dd2 with label fatboy-swap, 2,146,430 kB. No distribution installed yet.

## End-of-session handoff — November 5, 2026

Owner explicitly pauses until tomorrow; tired, awaiting Wiimote. Do not continue remote work during pause.

Debian PPC64 sid selected by owner after comparing ArchPOWER (original first candidate) and Debian (second candidate). Debian boots successfully from internal ps3dd1 and <redacted> login works. Kernel reports 6.4.0+ ppc64; approximately 197 MiB usable RAM, 2 GiB swap active. Root filesystem is ext3. Current /proc/partitions confirms ps3dd1/ps3dd2; do not infer a different target from blurry photos.

Build workspace on K1t3 (SSH alias krypton1t3, <redacted>): ~/FatBoy-build. Fedora 45 x86_64. Rootfs built, kernel/modules and initramfs installed, bluez and NetworkManager included. Kernel ps3-queue-v6.4 from Geoff Levand tree with setsid internal-drive patches. OpenSSL 4 compatibility guard added to unused PKCS11 ENGINE branch of certs/extract-cert.c. Default zImage wrapper failed on GCC C23 bool typedef; explicit vmlinux/modules build succeeded. Kernel and initrd copied and successfully booted. Root/account passwords entered privately by owner.

Transfer archive fatboy-debian.tar.gz (343 MB), SHA256 c4461ec9738d9a27edc5f80a1fc91490918d06953e34423f91bc8c5b8de24be7. Verified on K1t3, microSD in EE11, and FatBoy. Extracted successfully (exit 0); timestamp warnings due to Petitboot clock.

### Outstanding issue: Wi-Fi

Network <redacted>, WPA2-Personal; no Ethernet for FatBoy. wlan0 is shown as Ethernet by NetworkManager. wpa_supplicant 2.11 has wext support. Manual attempt hit tcgetattr stdin error while generating configuration. Later helper wifi.sh on microSD prompts privately, writes configuration, tries wext association, and saves wifi-results.txt. Do not rerun unchanged: driver repeatedly emits gelic_eurus_sync_cmd_worker: cmd issue failed, flooding all consoles. Ctrl+C/D do not stop kernel logs. This is not established as a password problem. Research points toward legacy Gelic/hypervisor EURUS interface access; investigate before additional association attempts. Do not run unreviewed firmware/hypervisor modification scripts.

Front power button brief press shut system down; owner rebooted. In Petitboot editor owner appended loglevel=1 to debian args for this boot only. Quiet boot and <redacted> login succeeded. This is not yet persistent. Last instruction: sudo systemctl stop NetworkManager; execution not confirmed. Wi-Fi service persistence and IP/DNS setup not completed. No SSH access to FatBoy established.

### User interaction constraints

Long commands transcribed across room are overwhelming and typo-prone. Use reviewed helpers on microSD and one or two short console commands. Magic Keyboard Lightning, no Touch ID, works wired; normally used with EE11, do not unpair it. Spare smaller Apple Bluetooth keyboard can be tried later. TR1K3Y gets hot; unplug when not needed after unmount. Its microSD mounts on EE11 as /Volumes/UNTITLED, and on FatBoy as /dev/sda1. K1t3 direct reader did not detect card.

Next session: resume from installed, bootable Debian; preserve working state. Diagnose Gelic Wi-Fi access, preferably by collecting bounded logs into a helper rather than repeated manual commands. Confirm graceful shutdown and whether quiet console settings need persistence.

## November 6 — Wi-Fi investigation resumed

Debian remains bootable. Temporary Ethernet is authorized for setup only; final goal is Wi-Fi. eth0 obtained 10.0.0.183. SSH as <redacted> using EE11's existing id_ed25519 now works; owner granted systemd-journal membership for log reading. Root/sudo passwords remain private; no passwordless sudo configured.

GameOS successfully connected to <redacted> and passed IP and Internet tests, confirming the radio can work in GameOS. Do not install the offered official system update. Subsequent OtherOS transitions hung with green power light, no HDMI and no USB power. Cold restart and disabling GameOS Internet Connection allowed Petitboot again; causality not fully established. QA flags reported disabled; not changed.

Petitboot read of ios.net.eurus.lpar returned 4,0. A guarded legacy repository modification test unbound sb_05, attempted changing to 0,0, got hvcall -6 (0xfffffffffffffffa), and readback remained 4,0. It stopped and attempted restoring/rebinding. No successful repository change established. Do not rerun unchanged or infer an access-denied error from -6.

Remote wifi-check.sh installed wireless-tools, lowered console kernel logging (dmesg -n 1, current boot), and set ONLY wlan0 unmanaged in NetworkManager (current runtime). eth0 remains connected. iwconfig recognizes IEEE 802.11bg, nickname gelic_wl. Bounded iwlist scan failed with ENOMEM and gelic_eurus_sync_cmd_worker command failure. Available memory about149 MiB. Linux6.4 source maps controller-command failures to ENOMEM too; not evidence of RAM exhaustion or wrong password. No direct wpa_supplicant association loop remains running; system D-Bus supplicant alone present.

K1t3 kernel source diagnostic change adds command number, LV1 status, bus and device to existing command failure message; no behavior/configuration changes. Built vmlinux successfully incrementally. Separate stripped candidate ~/FatBoy-build/vmlinux-wifi-diag SHA256 8d94be9139304a5e717dc8d3f93dcbb39d6555938038dca358367d21baa596a8. Original source backed up alongside ps3_gelic_wireless.c as .c.before-wifi-diag. Candidate not yet boot tested. Preserve current /boot/vmlinux, initrd and default Debian entry.

Diagnostic boot succeeded with fatboy_wifi_diag=1; automatic scan service completed exit0. Captured POST command11 and scan command3 both returning LV1 -16, CONDITION_NOT_SATISFIED (verified exact kernel asm/ps3.h). Thus ENOMEM userspace output masks rejected controller commands; authentication has not begun.

Located original source patches at https://github.com/sguerrini97/ps3linux-patches : 0160-gelic-disable-eurus-ctrl-iface.patch and 0100-lv1call-repo-node-lparid-param.patch. Prepared opt-in adaptation before ps3_open_hv_device. Guarded by GameOS LAID1070000002000001, hardware config bit0x40000, current partition id<64. Clears only current partition's access bit, preserves second value; logs write/readback. Adds separate seven-argument lv1_write_repository_node_lpar wrapper for syscall92; existing six-argument wrapper untouched. New parameter ps3_gelic.disable_eurus_ctrl_iface defaults false. No flash/disk-region writes in this compatibility code; repository runtime setting only. Existing source backups retained on K1t3.

Optional candidate built successfully, diff --check passes. ~/FatBoy-build/vmlinux-wifi-legacy SHA2561035000df8a3fd48c370f5ea89ef1717959df4ce7fc93f3092c69809937df5fe, staged in <redacted> home with wifi-legacy-install.sh. Installer adds separate debian-wifi-legacy entry using original initrd, loglevel1, diagnostic scan flag and opt-in parameter; preserves default Debian. Await owner installation and test reboot; no success claim yet. Earlier diagnostic installer also persisted wlan0-only unmanaged setting in NetworkManager conf.d and conditional fatboy-wifi-diag.service; eth0 remains managed.

Compatibility test boot completed. Guard passed (partition2, GameOS LAID and Fat hardware bit). Runtime interface bitmap0x4. Seven-argument syscall92 write returned -6 and verified readback remained0x4. Scan still returns LV1 -16, including command3 scan and command11. Ethernet10.0.0.183 still connected. This test did not fix Wi-Fi and made no verified controller setting change. Need investigate firmware's repository-write support or alternative documented controller API; do not repeat password entry/scans or claim the original helper timing was the cause.

## Memorial desktop requested

Owner wants a very lightweight graphical desktop showing a photo of all three brothers, to memorialize his younger brother (center in the photo), whose PS3 this was, and share it with their parents. Preserve photo content, fit full image without cropping/stretching. Source supplied: /Users/<redacted>/Downloads/The Bros Gibson Smiling at Home.png. Copied unchanged to FatBoy ~/Pictures/Memorial/brothers.png.

Prepared ~/desktop-install.sh: minimal Fluxbox + Xorg fbdev + libinput + xwallpaper + xterm, no recommended full-desktop packages or login manager. /dev/fb0 is ps3fb, 32bpp, virtual1688x964. Debian Ports package candidates available. Uses Xorg legacy wrapper for physical console only with needed root rights, explicit framebuffer config depth24. Turns display blanking off for memorial display. User session .xinitrc runs Fluxbox, sets complete photo using xwallpaper --no-randr --maximize, and waits for window manager. Hidden toolbar, one workspace, right-click menu: Terminal / Show family photo / Return to console. CtrlAltEnter opens terminal. Original .xinitrc and Xwrapper.config backed up if present. Manual startx first; no auto-login or automatic graphical boot configured yet. Await install and first display verification; no successful desktop claim yet.

First Fluxbox/Xorg desktop boot succeeded; photo fits full display, but user photo shows severe blue tint. Xorg24depth/32bpp ps3fb normal, 122Mi available RAM after desktop start. Reviewed upstream xwallpaper load_png.c: png_set_bgr + filler-after produces BGRA bytes then treats buffer as native PIXMAN_a8r8g8b8, without big-endian conversion; consistent with alpha255 becoming blue on PPC64. Original photo unchanged. Prepared ~/desktop-colors.sh to install feh and replace ~/.local/bin/memorial-wallpaper with feh --no-fehbg --bg-max, then refresh active DISPLAY0 as <redacted> with Xauthority. Await owner execution and visual confirmation of corrected colors. No desktop autostart yet.
