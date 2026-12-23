# Raye Linux for PS4

A unified PlayStation 4 Linux distribution (**Raye Linux**) compatible with **Aeolia**, **Belize**, and **Baikal** hardware, packaged as a single rootfs archive (`<name>-ps4-rootfs.tar.xz` / `distro.tar.xz`).

## Tested Hardware & Status

- **Confirmed Working:** PS4 Slim (**Baikal B1** southbridge), Firmware `14.02`, external USB boot.
- **Display Server:** Defaults to **KDE Plasma Wayland** (`startplasma-wayland` / `kwin_wayland`).
- **Unverified / Experimental:** Internal HDD installation and `ps4-mesa.tar.xz` 3D hardware acceleration—verify before flashing.

---

## Required Files

Download these files and place them on the root of a **FAT32 (MBR)** formatted USB drive:

1. **`<name>-ps4-rootfs.tar.xz`** *(downloaded as `distro.tar.xz`)* — Raye Linux rootfs (3.04 GB, Aeolia / Belize / Baikal unified)
   - Download from: [MediaFire](https://www.mediafire.com/file/3sxba79er8g38an/distro.tar.xz/file)
   - **Important:** Rename `distro.tar.xz` to match your kernel/build name (for example, `strawberry-ps4-rootfs.tar.xz`) if your `initramfs` / installer expects it.
2. **`bzImage`** — Unified Strawberry 7.3.4 PS4 Linux kernel
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)
3. **`initramfs.cpio.gz`** — Standard installer and boot initramfs
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)
4. **`bootargs.txt`** — Boot arguments file
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)

### Optional Files

- **`linux-2048mb-14.02.bin`** — Only needed if launching offline via GoldHEN instead of WebKitty. Copy to `/data/payloads/` on your PS4 via FTP. Download from [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases).
- **`ps4-mesa.tar.xz`** — *(Experimental / Optional)* 3D hardware acceleration (OpenGL/Vulkan). Download from [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases).

---

## Default Credentials

- **User:** `raye` / **Password:** `raye`
- **Root:** `root` / **Password:** `raye`

---

## Full Installation & Boot Tutorial

### Step 1: Prepare the USB Drive (Recommended)

1. Use a **USB 3.0** flash drive or external SSD (at least **16 GB+** recommended so you have room after extracting the 3.04 GB rootfs).
2. Format the drive as **FAT32** with an **MBR** partition table (not GPT or exFAT).
3. Copy these 4 files to the **root** of the USB drive (not inside any folder):
   - `<name>-ps4-rootfs.tar.xz` *(renamed from `distro.tar.xz` to match your kernel name, all lowercase)*
   - `bzImage`
   - `initramfs.cpio.gz`
   - `bootargs.txt`
4. Safely eject the USB drive from your PC.

### Step 2: Launch the Linux Payload on PS4

1. Plug the USB drive into your PS4 (if it fails to detect, try the other front USB port).
2. Connect a **USB keyboard and mouse** (recommended for first boot).
3. Open the PS4 web browser and navigate to **WebKitty**: `http://webkitty.arabpixel.net`
4. Run the exploit / **GoldHEN**, open the **Linux** tab, and select:
   - **Linux Loader 1GB** *(recommended for first-time installation)*, or **2GB**.
   - *Offline alternative:* Send `linux-2048mb-14.02.bin` from `/data/payloads/` via GoldHEN's payload loader.
5. Wait while the rescue shell automatically extracts `<name>-ps4-rootfs.tar.xz` and boots into Raye Linux. *(First boot takes longer because it unpacks the rootfs.)*
6. Log in using username `raye` and password `raye`.

### Step 3: Internal HDD Install (Optional / Untested)

> **Warning:** Internal HDD installation has not been verified on **Baikal B1**. On Baikal southbridge consoles, external USB 3.0 drives are generally the safest and easiest route.

1. Connect to your PS4 over FTP.
2. Place `bzImage`, `initramfs.cpio.gz`, and `bootargs.txt` in `/data/linux/boot/`.
3. Rename `distro.tar.xz` to `<name>-ps4-rootfs.tar.xz` matching your kernel/build name (e.g., `strawberry-ps4-rootfs.tar.xz`) and place it in `/user/home/`.
4. Use the `blue0x1/ps4-multiboot` internal HDD installer payload to extract and boot.

---

## Troubleshooting & Known Issues

### 1. Garbled / Striped Window Borders & Menus (Plasma Wayland)

**Symptom:** After booting to the desktop, window borders, panels, and menus show repeating stripes or checkerboard blocks while text inside terminal windows remains readable.

**Cause:** This image defaults to **KDE Plasma Wayland** (`startplasma-wayland` / `kwin_wayland`). Because Wayland does **not** read Xorg config files, editing `/etc/X11/xorg.conf.d/20-ps4-gpu.conf` has no effect in the default session. On the PS4 **Starsha2** (`1002:9923`) GPU, KWin's default OpenGL compositing and atomic modesetting cause border/UI corruption.

**Fix:** Open a terminal (or press `Ctrl + Alt + F2` to switch to a TTY) and run:

1. Force KWin Wayland to use software compositing and disable atomic modesetting permanently:
   ```bash
   printf 'KWIN_COMPOSE=Q\nLIBGL_ALWAYS_SOFTWARE=1\nKWIN_DRM_NO_AMS=1\n' | sudo tee -a /etc/environment
