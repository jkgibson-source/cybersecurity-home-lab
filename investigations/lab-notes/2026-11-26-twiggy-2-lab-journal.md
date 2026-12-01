# TWIGGY 2.0 Lab Journal

**Project date:** Thursday, November 26, 2026 (Thanksgiving Day, local time)<br>
**Project:** TWIGGY 2.0 — portable, offline, bare-metal AI and general-purpose storage<br>
**Hosts:** EE11 (macOS) for migration; Krypton1t3 (Fedora 45) for building, testing and deployment<br>
**Upstream:** https://github.com/alesha-pro/llm.asm — observed Git revision `48feccb`<br>
**Revision:** Expanded against the complete project conversation, including original terminal excerpts and screenshots.<br>
**Final status:** Operational from the physical USB via QEMU/KVM on Krypton1t3. Apple EFI/GRUB execution proven natively; native kernel execution and usable native I/O not proven.

## Evidence convention

- **Observed:** directly present in user-supplied terminal output or screenshots.
- **Session procedure:** commands supplied during the experiment; successful downstream output corroborates many steps, but a command-by-command transcript is not available for every step.
- **Proposed:** follow-up/recovery procedure, not represented as a completed experiment.

Reported kernel boot times and generation rates are guest-reported, not independent wall-clock measurements. All benchmark numbers below are single observations, not statistical averages over repeated trials.

## 1. Origin and objective

At approximately 03:55 local time, an X post led to the repository `alesha-pro/llm.asm`. Its description advertised Qwen3-0.6B inference, a bare-metal bootable OS, and a miniature GPT trainer in pure x86-64 NASM assembly without C or libc. This session used the bare-metal OS only; the trainer and Linux inference target were not tested.

The concept evolved from a single-model counterpart to the Burrow Model Vault: no concierge, no DA, no cloud inference, and no conventional guest OS. TWIGGY is a USB storage device, not a computer: the host supplies CPU, RAM, keyboard and display. Preserve general-purpose storage while adding an EFI-bootable AI partition and a QEMU fallback. No new hardware purchased. The original files would remain on SKORPVAULT rather than return to the newly formatted storage partition.

## 2. Phase 1 — Migration and verification on EE11

### Preflight (observed)

`diskutil list external physical`, `df -h /Volumes/TWIGGY /Volumes/SKORPVAULT`, and `ls -lah /Volumes/TWIGGY` established the following:

| Disk | Layout / capacity |
|---|---|
| `/dev/disk5` | 1 TB GPT; EFI 209.7 MB (`disk5s1`); SKORPVAULT 350.0 GB (`disk5s2`); SKORPDRIVE 649.7 GB (`disk5s3`); 134.9 MB free |
| `/dev/disk6` | TWIGGY, 31.0 GB GPT; EFI 209.7 MB (`disk6s1`); TWIGGY 30.8 GB (`disk6s2`) |
| TWIGGY mounted | `/Volumes/TWIGGY`, 29 GiB filesystem, 14 GiB used, 50% |
| SKORPVAULT mounted | `/Volumes/SKORPVAULT`, 326 GiB filesystem, 13 MiB used |

Other attached disks were not touched. The source inventory included `BurrowOS`, `burrowspeak`, `Eleven`, `FractureProtocol`, `Gauge`, `Kazm`, `Oriel`, `RitzKidz26`, `Sasori`, `Splice`, `WindowsSupport`, screenshots, firmware ZIPs, troubleshooting files, `DragonOS_Resolute_R1.iso` (3.7G), and `swapfile` (2.7G). The original TWIGGY filesystem was later identified on Fedora as vfat/FAT32.

### Copy procedure

```bash
mkdir -p /Volumes/SKORPVAULT/TWIGGY_Archive
rsync -rtv --progress --modify-window=2 \
  --exclude='/.fseventsd/' \
  --exclude='/.Spotlight-V100/' \
  --exclude='/System Volume Information/' \
  /Volumes/TWIGGY/ \
  /Volumes/SKORPVAULT/TWIGGY_Archive/
```

Observed transfer tail:

```text
sent 15047357754 bytes  received 368748 bytes  9261740 bytes/sec
total size is 15043064836  speedup is 1.00
```

Approximately 15.04 GB transferred; approximately 9.26 MB/s. This was a copy, not a move.

### Initial checksum dry run

```bash
rsync -rcnv --delete \
  --exclude='/.fseventsd/' \
  --exclude='/.Spotlight-V100/' \
  --exclude='/System Volume Information/' \
  /Volumes/TWIGGY/ \
  /Volumes/SKORPVAULT/TWIGGY_Archive/
echo "Verification exit status: $?"
```

Observed: 18,532 entries in the transfer set. Every listed discrepancy was an AppleDouble `._*` sidecar, including those for DragonOS ISO, firmware ZIPs, images, and documents. No ordinary payload file was flagged.

```text
sent 1977344 bytes  received 620 bytes  8634 bytes/sec
total size is 15043064836  speedup is 7605.33
Verification exit status: 0
```

Exit code 0 signifies successful execution of the comparison, not absence of differences. `-n` made `--delete` a dry-run reporting option; nothing was deleted.

### Final payload verification (observed, completed around 13:38)

```bash
rsync -rcnv --delete \
  --exclude='._*' \
  --exclude='/.fseventsd/' \
  --exclude='/.Spotlight-V100/' \
  --exclude='/System Volume Information/' \
  /Volumes/TWIGGY/ \
  /Volumes/SKORPVAULT/TWIGGY_Archive/
echo "Verification exit status: $?"
```

```text
Transfer starting: 18428 files

sent 1967533 bytes  received 20 bytes  9871 bytes/sec
total size is 15042638852  speedup is 7645.35
Verification exit status: 0
```

No filenames for copy/deletion appeared. **PASS for ordinary file contents**: 15,042,638,852 bytes, 18,428 transfer-set entries. Not a full bit-for-bit or resource-fork archive; excluded metadata and filesystem management directories were not certified. The archive location is `/Volumes/SKORPVAULT/TWIGGY_Archive/`. No separate per-file SHA-256 manifest was generated during this migration. SKORPVAULT stayed connected to EE11 during later USB reconstruction.

## 3. Phase 2 — Build and proof of concept on Krypton1t3

### Hardware and build preflight (observed)

| Item | Evidence |
|---|---|
| CPU | Intel Core i7-4770HQ @ 2.20 GHz; x86_64; 8 logical CPUs; VT-x |
| CPU flags | `avx2`, `f16c`, `fma`, `vmx` |
| KVM | `/dev/kvm` present and accessible (`crw-rw-rw-`, root:kvm) |
| RAM | 15 GiB total; 8.9 GiB available; 8 GiB swap, 2.1 GiB in use |
| Home filesystem | 232G total, 180G used, 49G available |
| Already present | git, make, ld, Python3, QEMU x86-64, grub2-mkrescue, xorriso |
| Missing | NASM |

```bash
sudo dnf install nasm
nasm -v
cd ~
git clone https://github.com/alesha-pro/llm.asm.git
cd llm.asm
git rev-parse --short HEAD
make os FAST_Q8=1
make os-check
```

Observed NASM: `NASM version 3.02 compiled on Jul 16 2026`; commit `48feccb`. Clone completed. The make output assembled `boot.asm`, `drivers.asm`, `runtime.asm`, `smp.asm`, `kernel.asm` and shared `math.asm`, `matmul.asm`, `tokenizer.asm`, `transformer.asm` using `-DBARE_METAL -DFAST_Q8=1`. `ld -m elf_x86_64` linked an ELF64 image with the project linker script; `objcopy -O elf32-i386` created the Multiboot-compatible executable.

Observed artifact (13:42): `build/asm-llm-os.elf`, 24,252 bytes, static stripped ELF32 i386 wrapper. Entry `0x10000c`. Two LOAD segments: executable `.text/.rodata` and writable `.bss`; no dynamic section. `.bss` size `0x21d000`, not included in disk payload. 4,167 lines in the bare-metal assembly/include/linker files reported by `wc`. The 32-bit loader wrapper is not evidence of 32-bit inference; kernel startup enters x86-64 long mode.

### Model preparation (session procedure)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy huggingface_hub
mkdir -p models
hf download Qwen/Qwen3-0.6B \
  config.json model.safetensors tokenizer.json \
  --local-dir models/qwen3-0.6b-bf16
python scripts/export_weights.py \
  --model-dir models/qwen3-0.6b-bf16 \
  --out models/qwen3-0.6b-q8_0.asmbin \
  --scale-dtype fp16
ls -lh models/qwen3-0.6b-q8_0.asmbin
```

The full download/export log was not pasted; later guest output and the deployed model file confirm a successful usable Q8_0 model (614 MiB, 28 layers). Python is a build-time dependency, not part of the guest or its launcher.

### Direct kernel boot

```bash
qemu-system-x86_64 \
  -enable-kvm -cpu host -m 2G -smp 4 \
  -kernel build/asm-llm-os.elf \
  -initrd models/qwen3-0.6b-q8_0.asmbin \
  -nic none -nographic
```

Initial screenshot showed only SeaBIOS; a corrected screenshot confirmed the original four-vCPU launch succeeded. No one-core workaround was required. The guest reported 4/4 cores, 2047 MiB RAM, 449 MiB arena, boot 439.53 ms, model at `0x00323000`, context 2048.

First prompt: `Hello! Welcome to the Burrow.`<br>
Response: `Hello! Welcome to the Burrow. Let me know if there's anything I can assist you with!`

Prefill: 20 tokens in 503.72 ms (39.70 tok/s); decode: 21 tokens in 782.31 ms (25.57 tok/s). `/bench` then completed the CPU-cache explanation benchmark (see ledger).

### Conversation and reasoning tests

After `/clear` (`ctx=0/2048`), assigned name TWIGGY, location the Burrow and storage capacity 32 GB. The next answer correctly recalled name and location and volunteered 32 GB. On a third prompt asking for the capacity, the model contradicted itself: “I don't have any storage capacity, but I can store a lot of information.” Context was only 222/2048. This demonstrates partial contextual recall, not persistent memory or actual filesystem access.

| Prompt | Prefill tok/s | Decode tok/s | Tokens decoded | Outcome |
|---|---:|---:|---:|---|
| Identity assignment | 39.43 | 26.85 | 59 | Accepted |
| Name/location recall | 35.19 | 26.76 | 44 | Correct, including capacity |
| Capacity recall | 35.83 | 24.68 | 25 | Incorrect |

Reasoning test prompt (same question for all three runs):

> The Burrow has three storage drives, each containing 12 files. I delete 7 files in total and add 4 new files. How many files remain? Explain your reasoning.

With `/think`, default generation stopped at 128 tokens before completing the arithmetic. The session then rebooted with the following boot parameters:

```bash
qemu-system-x86_64 \
  -enable-kvm -cpu host -m 2G -smp 4 \
  -kernel build/asm-llm-os.elf \
  -initrd models/qwen3-0.6b-q8_0.asmbin \
  -append "max_tokens=512 ctx=2048" \
  -nic none -nographic
```

Boot reported 255.00 ms. After `/think`, it reached 33 but repeated its checking and hit the 512-token limit without a formal final answer. `/clear` and `/nothink` produced the correct complete explanation and final answer.

| Mode | Budget | Prefill | Decode | Decode duration | Result |
|---|---:|---:|---:|---:|---|
| Think | 128 | 38.39 tok/s | 27.16 tok/s | 4676.75 ms | Incomplete |
| Think | 512 | 40.03 tok/s | 24.97 tok/s | 20463.18 ms | Correct arithmetic reached, final answer incomplete |
| Direct | 512 | 38.55 tok/s | 24.40 tok/s | 7130.24 ms | Complete; 175 tokens; answer 33 |

Decision: `max_tokens=512 ctx=2048 think=0` for the baseline. Thinking remains optional. The direct-answer test is not a broad evaluation of reasoning accuracy.

### Customized hybrid ISO

Fedora uses `grub2-mkrescue`/`grub2-mkstandalone`. Session procedure checked `rpm -q grub2-pc-modules grub2-efi-x64-modules mtools` and advised installing missing packages (installation log not retained).

```bash
sed -e 's/grub-mkrescue/grub2-mkrescue/g' \
    -e 's/grub-mkstandalone/grub2-mkstandalone/g' \
    scripts/mkiso.sh | bash -s -- \
    build/asm-llm-os.elf \
    models/qwen3-0.6b-q8_0.asmbin \
    build/TWIGGY-AI.iso \
    'max_tokens=512 ctx=2048 think=0'

ls -lh build/TWIGGY-AI.iso
xorriso -indev build/TWIGGY-AI.iso -report_el_torito plain
sha256sum build/TWIGGY-AI.iso
```

Observed 15:32: `639M`; xorriso 1.5.8.pl02; 327020 blocks; volume ID `ISOIMAGE`; El Torito BIOS and UEFI boot images. BIOS path `/boot/grub/i386-pc/eltorito.img`, UEFI path `/efi.img`. Hybrid MBR/GPT/APM boot metadata reported.

```text
3426d9c33d081b99d3e463d5d361606faefdc2116779ffb7f673e1905c3cadb6  build/TWIGGY-AI.iso
```

Embedded config inspected and confirmed:

```bash
mkdir -p /tmp/twiggy-inspect
xorriso -osirrox on -indev build/TWIGGY-AI.iso \
  -extract /boot/grub/grub.cfg /tmp/twiggy-inspect/grub.cfg
cat /tmp/twiggy-inspect/grub.cfg
```

```grub
serial --unit=0 --speed=115200 --word=8 --parity=no --stop=1
terminal_input console serial
terminal_output console serial
set timeout=0
set default=0

menuentry "asm-llm OS v2.0 (Bare-Metal Qwen3-0.6B in Pure x86-64 Assembly)" {
    multiboot /boot/asm-llm-os.elf max_tokens=512 ctx=2048 think=0
    module /boot/model.asmbin
    boot
}
```

### BIOS ISO test

```bash
qemu-system-x86_64 -enable-kvm -cpu host -m 2G -smp 4 \
  -cdrom build/TWIGGY-AI.iso -boot d -nic none \
  -vga std -serial stdio -monitor none -no-reboot
```

Observed colored VGA console and successful `/bench`, boot 819.24 ms, model address `0x00322000`. `/halt` cleanly powered off VM.

### UEFI ISO test

```bash
find /usr/share -iname 'OVMF*.fd' 2>/dev/null
cp /usr/share/OVMF/OVMF_VARS.fd build/TWIGGY-OVMF-VARS.fd
qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -m 2G -smp 4 \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/OVMF/OVMF_CODE.fd \
  -drive if=pflash,format=raw,unit=1,file=build/TWIGGY-OVMF-VARS.fd \
  -cdrom build/TWIGGY-AI.iso -boot d -nic none \
  -vga std -serial stdio -monitor none -no-reboot
```

OVMF paths were observed under `/usr/share/OVMF/` and `/usr/share/edk2/ovmf/`. Non-Secure-Boot CODE and private copy of VARS used. Graphical window reported:

```text
WARNING: no console will be available to OS
error: ../../grub-core/video/video.c:grub_video_set_mode:761:no suitable video mode found.
```

Despite that warning, serial input/output in Konsole worked and `/bench` completed at 28.25 tok/s. UEFI kernel and inference PASS in QEMU; graphical output FAIL. The exact kernel boot duration for this test was not visible in the retained screenshot.

### Source and native hardware reconnaissance

```bash
grep -inE 'framebuffer|multiboot|0xb8000|ps/2|ps2' \
  02-baremetal-os/{boot,drivers,kernel}.asm
cat /sys/class/dmi/id/product_name
lsusb
lsusb -t
lspci -nn | grep -Ei 'VGA|Display|3D|USB'
sudo dmesg | grep -Ei 'i8042|serio|atkbd|ps/2'
cat /proc/fb
sudo dmesg | grep -Ei 'efifb|simpledrm|simple-framebuffer|GOP'
```

Observed source: Multiboot 1 header, entry to 64-bit long mode; VGA text at `0xB8000` 80x25 (`drivers.asm` line 101); PS/2 scan-code polling at ports `0x60/0x64` (line 417); simultaneous COM1 and PS/2 interactive reader (line 477); Multiboot module and cmdline parsing in `kernel.asm` (lines 86, 109, 132, 1034). No framebuffer or native USB input implementation identified in this inspection.

Observed hardware:

| Item | Value |
|---|---|
| DMI | MacBookPro11,2 |
| Graphics | PCI `00:02.0`, Intel Crystal Well `[8086:0d26]`, rev 08 |
| USB controller | PCI `00:14.0`, Intel 8 Series/C220 xHCI `[8086:8c31]`, rev 05 |
| Keyboard/trackpad | Apple USB `05ac:0262`, bus 001 port 012, 12 Mb/s; interfaces 0/1 `usbhid`, interface 2 `bcm5974` |
| Bluetooth hub | Broadcom `0a5c:4500`; controller `05ac:8289` |
| Root hubs | xHCI USB 2.0 (14 ports) and USB 3.0 (6 ports) |

No output from PS/2 or framebuffer dmesg greps; `/proc/fb` absent. These observations do not establish that firmware GOP is absent or that firmware legacy emulation is impossible. They do establish the keyboard uses USB under Fedora.

### UEFI virtual USB test

```bash
qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -m 2G -smp 4 \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/OVMF/OVMF_CODE.fd \
  -drive if=pflash,format=raw,unit=1,file=build/TWIGGY-OVMF-VARS.fd \
  -device qemu-xhci,id=xhci \
  -drive if=none,id=twiggy,format=raw,readonly=on,file=build/TWIGGY-AI.iso \
  -device usb-storage,bus=xhci.0,drive=twiggy,bootindex=1 \
  -nic none -serial stdio -monitor none -no-reboot
```

Serial `/bench` succeeded. This establishes firmware/GRUB could read the virtual USB; it does not demonstrate a guest xHCI driver.

## 4. Phase 3 — Reconstruct physical TWIGGY

On K1t3 the USB was identified as `/dev/sdb` (28.9 GiB, USB Flash Disk), with old EFI 200M and TWIGGY 28.7G vfat partitions unmounted. Internal Apple SSD `/dev/sda` (233.8G) was not touched. `parted`, `mkfs.fat`, `mkfs.exfat`, `grub2-mkstandalone` present; `sgdisk` absent and not needed.

**Historical destructive commands, NOT everyday operations. `/dev/sdb` was the device then, not a permanent identifier.** Original payload was verified on SKORPVAULT prior to erasure.

```bash
sudo parted -s /dev/sdb \
  mklabel gpt \
  mkpart TWIGGYAI fat32 1MiB 2049MiB \
  set 1 esp on \
  mkpart TWIGGY 2049MiB 100% \
  set 2 msftdata on
sudo partprobe /dev/sdb
sudo udevadm settle
sudo parted /dev/sdb print
sudo mkfs.fat -F 32 -n TWIGGYAI /dev/sdb1
sudo mkfs.exfat -L TWIGGY /dev/sdb2
lsblk -o NAME,PATH,SIZE,FSTYPE,LABEL,PARTLABEL,MOUNTPOINTS /dev/sdb
sudo parted /dev/sdb print
```

Observed final `parted`:

```text
Model: General USB Flash Disk (scsi)
Disk /dev/sdb: 31.0GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt

Number  Start   End     Size    File system  Name      Flags
 1      1049kB  2149MB  2147MB  fat32        TWIGGYAI  boot, esp
 2      2149MB  31.0GB  28.9GB  exfat        TWIGGY    msftdata
```

`lsblk` showed 2G vfat `TWIGGYAI` and 26.9G exfat `TWIGGY`. mkfs.fat 4.2; exfatprogs 1.4.5 (2026-11-18), cluster size 32768, filesystem UUID `<redacted>`. Exact last LBA, GPT GUIDs/PARTUUIDs and FAT UUID were not captured; do not infer them from rounded `parted` output. The exFAT formatter's `Partition table: none` pertains to the partition being formatted, not absence of a disk-level GPT.

## 5. Phase 4 — Deploy standalone GRUB and AI

```bash
cd ~/llm.asm
sudo mkdir -p /mnt/twiggyai
sudo mount /dev/sdb1 /mnt/twiggyai
findmnt /mnt/twiggyai
cat > build/twiggy-grub.cfg <<'EOF'
set timeout=5
set default=0

menuentry "TWIGGY AI - The Burrow" {
    search --no-floppy --label --set=root TWIGGYAI
    multiboot /boot/asm-llm-os.elf max_tokens=512 ctx=2048 think=0
    module /boot/model.asmbin
    boot
}
EOF
grub2-mkstandalone \
  -O x86_64-efi \
  --modules="part_gpt fat search search_label normal multiboot" \
  -o build/BOOTX64.EFI \
  "boot/grub/grub.cfg=build/twiggy-grub.cfg"
sudo mkdir -p /mnt/twiggyai/{EFI/BOOT,boot,VM}
sudo cp build/BOOTX64.EFI /mnt/twiggyai/EFI/BOOT/
sudo cp build/asm-llm-os.elf /mnt/twiggyai/boot/
sudo cp models/qwen3-0.6b-q8_0.asmbin /mnt/twiggyai/boot/model.asmbin
sudo cp build/TWIGGY-AI.iso /mnt/twiggyai/VM/
sync
sudo find /mnt/twiggyai -type f -exec ls -lh {} \;
df -h /mnt/twiggyai
sudo sha256sum /mnt/twiggyai/VM/TWIGGY-AI.iso
sudo cmp build/asm-llm-os.elf /mnt/twiggyai/boot/asm-llm-os.elf && echo "Kernel: MATCH"
sudo cmp models/qwen3-0.6b-q8_0.asmbin /mnt/twiggyai/boot/model.asmbin && echo "Model: MATCH"
sudo cmp build/BOOTX64.EFI /mnt/twiggyai/EFI/BOOT/BOOTX64.EFI && echo "Bootloader: MATCH"
```

Observed 16:00: EFI binary 14M, kernel 24K, model 614M, ISO 639M. FAT32 2.0G, 1.3G used, 779M available, 62%. ISO SHA-256 matched exactly; all three `cmp` checks returned MATCH. Standalone EFI configuration is embedded in `BOOTX64.EFI` and uses volume-label search. The physical partition layout is EFI-only at this point, not a proven legacy BIOS USB layout; the separate hybrid ISO retains BIOS and UEFI optical/virtual boot support.

### Actual physical USB through QEMU

Historical procedure, with disk verified and both partitions unmounted:

```bash
cd ~/llm.asm
sync
sudo umount /mnt/twiggyai
lsblk -o NAME,SIZE,TRAN,FSTYPE,LABEL,MOUNTPOINTS /dev/sdb
cp /usr/share/OVMF/OVMF_VARS.fd build/TWIGGY-PHYSICAL-VARS.fd
sudo setfacl -m "u:$USER:r" /dev/sdb
qemu-system-x86_64 -enable-kvm -machine q35 -cpu host -m 2G -smp 4 \
  -drive if=pflash,format=raw,unit=0,readonly=on,file=/usr/share/OVMF/OVMF_CODE.fd \
  -drive if=pflash,format=raw,unit=1,file=build/TWIGGY-PHYSICAL-VARS.fd \
  -device qemu-xhci,id=xhci \
  -drive if=none,id=twiggy,format=raw,readonly=on,file=/dev/sdb \
  -device usb-storage,bus=xhci.0,drive=twiggy,bootindex=1 \
  -nic none -serial stdio -monitor none -no-reboot
```

Observed `/bench`: 38.47 tok/s prefill, 27.24 tok/s decode; `/halt` successful; `sudo setfacl -x "u:$USER" /dev/sdb` shown afterward. This validates the actual physical GPT/FAT32/standalone EFI chain, model and kernel in a virtual hardware environment. No need for the internal SSD's model/kernel to serve as guest boot files.

### Native MacBook boot

K1t3 powered down and restarted with Option key; selected removable EFI Boot. Photo shows GRUB's same warning and no suitable video mode error as virtual UEFI. **Native firmware discoverability and GRUB execution PASS; kernel handoff/inference UNCONFIRMED.** No accessible COM1 equivalent on the physical machine, no native framebuffer output or input demonstrated. This is not a native inference failure proven by evidence either. Returned to Fedora; drive device name became `/dev/sdc` (the `/dev/sdb` listing was 0B). Both partitions remained visible.

## 6. Phase 5 — Operational validation

### Storage (observed)

```bash
udisksctl mount -b /dev/disk/by-label/TWIGGY
df -h "/run/media/$USER/TWIGGY"
TESTFILE=$(mktemp "/run/media/$USER/TWIGGY/test.XXXXXX")
printf 'TWIGGY 2.0 storage validation\n' > "$TESTFILE"
sync
printf 'TWIGGY 2.0 storage validation\n' | \
  cmp - "$TESTFILE" && echo "Storage integrity: PASS" && rm "$TESTFILE"
```

`/dev/sdc2` mounted at `/run/media/<user>/TWIGGY` (local account name omitted here). 27G total, 192K used, 27G available, 1% reported. `Storage integrity: PASS`. exFAT supports >4 GiB files by design, but no actual >4 GiB transfer or Windows/macOS access was tested in this session.

### Launcher

Installed `~/.local/bin/twiggy` as specified in the companion Operational Runbook. It locates `/dev/disk/by-label/TWIGGYAI`, mounts with `udisksctl` if necessary, checks `/VM/TWIGGY-AI.iso`, and executes QEMU/KVM with 4 vCPUs, 2 GiB RAM, no NIC and a terminal console. It does not require the build directory, Python or raw device access. Successful benchmark and shutdown observed from the host launcher (boot 485.17 ms).

Portable launcher procedure:

```bash
AI_MOUNT=$(findmnt -rn -S "$(readlink -f /dev/disk/by-label/TWIGGYAI)" -o TARGET)
echo "$AI_MOUNT"
sudo cp ~/.local/bin/twiggy "$AI_MOUNT/twiggy.sh"
cmp ~/.local/bin/twiggy "$AI_MOUNT/twiggy.sh" && echo "Portable launcher: VERIFIED"
sync
bash "$AI_MOUNT/twiggy.sh"
```

The final screenshot shows the portable launcher reaching `asm-llm>` with 4/4 cores, 2047 MiB RAM, 449 MiB arena, model at `0x00322000`, 28 layers, context 2048 and 84.41 ms reported boot. The literal `cmp` result for the launcher was not pasted; the successful launch was observed in context. A new independent launcher digest remains to be recorded.

## 7. Consolidated benchmark ledger

All six `/bench` runs used 4 vCPUs and 2 GiB configured RAM on K1t3. All generated 53 tokens after 25 prompt tokens; the display-reported rates are preserved as given, even if simple division of the printed token count and time differs slightly.

| Run | Kernel boot (ms) | Prefill ms | Prefill tok/s | Decode ms | Decode tok/s |
|---|---:|---:|---:|---:|---:|
| Direct kernel | 439.53 | 635.11 | 39.36 | 1880.00 | 27.66 |
| BIOS ISO | 819.24 | 734.04 | 34.06 | 2205.75 | 23.57 |
| UEFI ISO (serial) | not captured | 640.05 | 39.06 | 1841.00 | 28.25 |
| UEFI virtual USB ISO (serial) | not captured | 639.26 | 39.11 | 1885.56 | 27.58 |
| Actual TWIGGY USB through QEMU | not captured | 649.79 | 38.47 | 1908.71 | 27.24 |
| Host launcher (BIOS ISO) | 485.17 | 637.87 | 39.19 | 1848.06 | 28.14 |

Additional observed kernel boot timings: 255.00 ms extended-token direct boot; 84.41 ms portable launcher boot-to-prompt (no separate benchmark captured). Peak single benchmark decode 28.25 tok/s; no repeated-run variance or thermal controls.

## 8. Final artifact and configuration ledger

```text
TWIGGY (31.0 GB physical, 28.9 GiB)
├── GPT partition 1: TWIGGYAI (2 GiB, FAT32, ESP)
│   ├── EFI/BOOT/BOOTX64.EFI
│   ├── boot/asm-llm-os.elf
│   ├── boot/model.asmbin
│   ├── VM/TWIGGY-AI.iso
│   └── twiggy.sh
└── GPT partition 2: TWIGGY (26.9 GiB, exFAT, <redacted>)
```

| Artifact | Historical evidence |
|---|---|
| upstream commit | `48feccb`; full commit ID not recorded |
| `build/asm-llm-os.elf` | 24,252 bytes; copied kernel `cmp` MATCH; SHA-256 not captured |
| `models/qwen3-0.6b-q8_0.asmbin` | 614 MiB reported; copied model `cmp` MATCH; SHA-256 not captured |
| `build/BOOTX64.EFI` | 14 MiB reported; copied bootloader `cmp` MATCH; SHA-256 not captured |
| `build/TWIGGY-AI.iso` / `VM/TWIGGY-AI.iso` | 639 MiB reported; both SHA-256 `3426d9c33d081b99d3e463d5d361606faefdc2116779ffb7f673e1905c3cadb6` |
| `build/twiggy-grub.cfg` | exact text above; embedded into standalone EFI; no SHA-256 captured |
| `~/.local/bin/twiggy` and `/twiggy.sh` | successful launches; no historical SHA-256 captured |

Baseline: `asm-llm OS v2.0`, x86-64, NASM 3.02, `FAST_Q8=1`, Qwen3-0.6B Q8_0, FP16 scales, 28 layers, context 2048, max_tokens 512, think 0, no NIC. No DA or concierge. Commands observed in banner: `/clear`, `/think`, `/nothink`, `/bench`, `/halt`, `/help`. No evidence of guest access to the exFAT storage or persistent conversational memory.

## 9. Closeout

- Migration: ordinary payload verified with noted exclusions.
- Build/VM proof, both ISO firmware paths, virtual USB and actual physical USB under QEMU: PASS.
- GPT reconstruction and component verification: PASS.
- Native EFI recognition/GRUB execution: PASS; console error; native kernel status unknown.
- Storage mount/write/read/compare: PASS on Fedora.
- Host and portable launchers: operational on K1t3.
- Future: native UEFI framebuffer and USB HID, Jynx13, other OS storage access, actual >4 GiB transfer, full hashes and off-device device image. No such tests are represented as completed.

## Sources

Primary: full November 26, 2026 TWIGGY project conversation, user terminal transcripts, and screenshots (including native boot photo). Earlier screenshots and terminal outputs restored in this revision; screenshots themselves are not embedded. Local account identifier omitted for portability/privacy; device and host names retained.

Upstream reference links (revision pinned in session; this revision of the journal did not independently re-fetch them):

- https://github.com/alesha-pro/llm.asm/blob/48feccb/README.md
- https://github.com/alesha-pro/llm.asm/blob/48feccb/02-baremetal-os/README.md
- https://github.com/alesha-pro/llm.asm/blob/48feccb/scripts/mkiso.sh
- https://github.com/alesha-pro/llm.asm/blob/48feccb/Makefile
