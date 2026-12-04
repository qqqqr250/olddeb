# OldDeb

OldDeb is a tiny, plain & old-hardware-friendly Linux distribution for 32-bit
and 64-bit PCs that still have a job to do.

Debian 12 "bookworm" · CLI first · optional deshell desktop · BIOS · i386 + amd64

Read more at **[qqqqr250.github.io/olddeb](https://qqqqr250.github.io/olddeb)**
and [download the latest release](https://github.com/qqqqr250/olddeb/releases/latest).

![OldDeb desktop](docs/assets/desktop.png)

## Quick start

```sh
gh release download v12.3 -R qqqqr250/olddeb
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
launcher include Terminal, htop, Midnight Commander, **Helium** (amd64) or
**Firefox ESR** (i386), and **Install OldDeb to disk**. The desktop needs about
512 MB RAM; the console stays comfortable at 256 MB. Helium is a modern
Chromium build: it runs at 512 MB but the first launch is slow (give it a
minute or two); 1 GB is comfortable.

![OldDeb launcher](docs/assets/launcher.png)

To install to a disk:

```sh
sudo install-to-disk
```

| Live ISO (v12.3) | Raw disk image (v12.3) | Rootfs tarball (v12.3) |
|---|---|---|
| live system + installer + persistence + desktop | MBR/ext4 + GRUB, `dd` to disk, desktop included | zstd tar of the root filesystem, desktop included |
| i386 644 MB · amd64 735 MB | i386 532 MB · amd64 604 MB | i386 539 MB · amd64 611 MB |

Every artifact is the same system: CLI first, with Xorg, Openbox and deshell a
single `startx` away, and the `olddeb-*` update packages already installed. On
the disk images, log in on tty1 as `user` / `live`; `sudo` asks for the
password and there is no autologin. Run `startx` for the desktop.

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

## Browser

On amd64 the default browser is [Helium](https://helium.computer/), a
Chromium-based browser bundled with the system. On i386 the default is Debian's
32-bit Firefox ESR: Helium publishes x86_64 and arm64 builds only, so it cannot
run on a 32-bit CPU. `xdg-open`, `x-www-browser`, `$BROWSER` and the launcher all
open the right browser, and links2/w3m remain installed for text-only or very
low-RAM machines.

## Updates

OldDeb's own components (desktop, browser, installer, low-RAM tuning) are
Debian packages served from the OldDeb apt repository:

```
deb [trusted=yes] https://qqqqr250.github.io/olddeb/repo ./
```

Installed systems update in place — no reinstall for a new OldDeb release:

```sh
sudo apt update && sudo apt upgrade
```

Debian security updates come from Debian's own repositories, as usual. If you
installed v12.2 or earlier, enable the OldDeb repository once:

```sh
curl -fLO https://github.com/qqqqr250/olddeb/releases/download/v12.3/olddeb-repo_12.3_all.deb
sudo apt install ./olddeb-repo_12.3_all.deb
sudo olddeb-enable-repo --install
```

The repository is unsigned and served over HTTPS; apt trusts it explicitly.
Reinstalling is only needed when the base distribution changes (for example
Debian 12 → 13).

## Notes

- i686-class CPU minimum (no 486/Pentium I); 256 MB RAM boots, 512 MB is
  comfortable. The desktop needs the upper end of that. Firefox ESR on i386
  needs SSE2 (Pentium 4 / Athlon 64 era or newer); links2 and w3m remain for
  older CPUs.
- zram (50 %, zstd), earlyoom and volatile journald keep low-RAM machines
  usable; networking through `dhcpcd`.
- Debian 12 is the last bootable 32-bit Debian; LTS support ends June 2028.

## License

OldDeb is released under the [MIT License](https://opensource.org/licenses/MIT).
