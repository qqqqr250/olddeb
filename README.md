# OldDeb

OldDeb is a tiny, plain & old-hardware-friendly Linux distribution for 32-bit
and 64-bit PCs that still have a job to do.

Debian 12 "bookworm" · CLI first · optional deshell desktop · BIOS · i386 + amd64

Read more at **[qqqqr250.github.io/olddeb](https://qqqqr250.github.io/olddeb)**
and [download the latest release](https://github.com/qqqqr250/olddeb/releases/latest).

![OldDeb desktop](docs/assets/desktop.png)

## Quick start

```sh
gh release download v12.1 -R qqqqr250/olddeb
sha256sum -c SHA256SUMS
sudo dd if=olddeb-12-i386-desktop.iso of=/dev/sdX \
        bs=4M status=progress conv=fsync
```

Boot the medium and log in as `user` / `live` (autologin on tty1, passwordless
`sudo`). It starts on a text console. For the desktop — Xorg, Openbox and the
[deshell](https://github.com/qqqqr250/deshell) shell — run:

```sh
startx
```

You get the panel, launcher, notifications and system tray; `Super+Space` opens
the launcher, right-clicking the desktop opens the Openbox menu. Programs in the
launcher include Terminal, htop, Midnight Commander, links2 and **Install OldDeb
to disk**. The desktop needs about 512 MB RAM; the console stays comfortable at
256 MB.

![OldDeb launcher](docs/assets/launcher.png)

To install to a disk:

```sh
sudo install-to-disk
```

| Live ISO (v12.1) | Raw disk image (v12.2) | Rootfs tarball (v12.2) |
|---|---|---|
| live system + installer + persistence + desktop | MBR/ext4 + GRUB, `dd` to disk, desktop included | zstd tar of the root filesystem, desktop included |
| i386 584 MB · amd64 618 MB | i386 482 MB · amd64 507 MB | i386 490 MB · amd64 510 MB |

Every artifact is the same system: CLI first, with Xorg, Openbox and deshell a
single `startx` away. The live ISOs are unchanged from v12.1; v12.2 rebuilds
the raw images and rootfs tarballs from that desktop-enabled source. On the
disk images, log in on tty1 as `user` / `live`; `sudo` asks for the password
and there is no autologin. Run `startx` for the desktop.

## Persistence

Add an ext4 partition labelled `persistence` holding a `persistence.conf`
with the line `/ union`. The default command line already contains
`persistence`, so changes under `/` survive reboots.

## Ventoy

The ISO boots through [Ventoy](https://www.ventoy.net/) on BIOS machines
(tested with 1.1.18, "Boot in normal mode"). UEFI and Secure Boot are not
supported: the ISO is BIOS-only by design. Ventoy's built-in `.dat`
persistence is for casper-based distros and is ignored by `live-boot`, so use
the ext4 persistence partition above instead.

## Build from source

The live-build configuration, hooks and scripts live in
[olddeb-build](https://github.com/qqqqr250/olddeb-build):

```sh
git clone https://github.com/qqqqr250/olddeb-build
cd olddeb-build
sudo ./scripts/build.sh i386            # or amd64
sudo ./scripts/make-disk-image.sh i386
sudo ./scripts/make-rootfs.sh i386
```

Artifacts are written to `out/`. The full procedure is in the
[website](https://qqqqr250.github.io/olddeb); boot and persistence evidence is
in [olddeb-verification](https://github.com/qqqqr250/olddeb-verification).

## Notes

- i686-class CPU minimum (no 486/Pentium I); 256 MB RAM boots, 512 MB is
  comfortable. The desktop needs the upper end of that.
- zram (50 %, zstd), earlyoom and volatile journald keep low-RAM machines
  usable; networking through `dhcpcd`.
- Debian 12 is the last bootable 32-bit Debian; LTS support ends June 2028.

## License

OldDeb is released under the [MIT License](https://opensource.org/licenses/MIT).
