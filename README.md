# Raye Linux for PS4

A unified PlayStation 4 Linux distribution (**Raye Linux**) compatible with **Aeolia**, **Belize**, and **Baikal** hardware, packaged as a single `distro.tar.xz` rootfs.

## Required Files

Download these files and place them on the root of a **FAT32 (MBR)** formatted USB drive:

1. **`distro.tar.xz`** — Raye Linux rootfs (3.04 GB, Aeolia / Belize / Baikal unified)
   - Download from : [mediafire/file/3sxba79er8g38an/distro.tar.xz/file](https://www.mediafire.com/file/3sxba79er8g38an/distro.tar.xz/file) .
2. **`bzImage`** — Unified Strawberry 7.3.4 PS4 Linux kernel
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)
3. **`initramfs.cpio.gz`** — Standard installer and boot initramfs
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)
4. **`bootargs.txt`** — Boot arguments file
   - Download from: [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases)

### Optional Files
- **`linux-2048mb-14.02.bin`** — Only needed if launching offline via GoldHEN instead of WebKitty. Copy to `/data/payloads/` on your PS4 via FTP. Download from [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases).
- **`ps4-mesa.tar.xz`** — Optional 3D hardware acceleration (OpenGL/Vulkan). Download from [blue0x1/ps4-multiboot Releases](https://github.com/blue0x1/ps4-multiboot/releases).

## Default Credentials
- **User:** `raye` / **Password:** `raye`
- **Root:** `root` / **Password:** `raye`

## Installation & Booting

### USB Install (Recommended)
1. Format a USB drive as **FAT32 (MBR)**.
2. Copy `distro.tar.xz`, `bzImage`, `initramfs.cpio.gz`, and `bootargs.txt` to the **root** of the USB drive.
   - Keep `distro.tar.xz` named exactly as-is (all lowercase).
3. Plug the USB drive into your PS4 and open the browser to **WebKitty** (`http://webkitty.arabpixel.net`).
4. Run the exploit/GoldHEN, go to the **Linux** tab, and select **Linux Loader 1GB** (recommended for first install) or **2GB**.
   - *(Alternatively, send `linux-2048mb-14.02.bin` via GoldHEN's payload loader.)*
5. The rescue shell will automatically extract `distro.tar.xz` and boot into Raye Linux.

### Internal HDD Install (Optional)
`distro.tar.xz` works for both USB and internal HDD installs—only the `initramfs` and file placement change:
- To use the `blue0x1/ps4-multiboot` internal HDD installer over FTP, place `bzImage`, `initramfs.cpio.gz`, and `bootargs.txt` in `/data/linux/boot/`, and rename/place your archive as `<name>-ps4-rootfs.tar.xz` in `/user/home/`.
- *(Note: On **Baikal** southbridge consoles, external USB 3.0 drives are generally the safest and easiest route.)*

## Credits & Upstream Sources
- **Raye Linux PS4 Port & Packaging:** [TAHA14P](https://github.com/TAHA14P)
- **Raye Linux Upstream:** [Raye Linux on GitHub](https://github.com/Raye-Linux) · [Raye Linux Official Website](https://www.rayelinux.com/en/)
- **Kernels, `initramfs.cpio.gz`, `bootargs.txt`, and payloads:** [blue0x1/ps4-multiboot](https://github.com/blue0x1/ps4-multiboot/releases)
- **Strawberry PS4 Linux kernel source:** [rmuxnet/linux](https://gitlab.com/rmuxnet/linux)
