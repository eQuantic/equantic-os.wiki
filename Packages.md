# Packages

> 🌐 This page in: **English** · [Português](Packages-pt-BR) · [Español](Packages-es) · [Français](Packages-fr) · [Deutsch](Packages-de)

Every recipe in the repository, what it is for, and how its source was verified. The comment above
each recipe's `[source]` is the authority; this page gathers them.

## Base system

| Recipe | Version | For | Source verified by |
|---|---|---|---|
| `filesystem` | 0.1 | the root layout and the merged-`/usr` symlinks | built from the recipe's folder |
| `linux-headers` | 7.3.8 | kernel headers for glibc and everything above it | kernel.org's signed `sha256sums.asc` |
| `linux` | 7.3.8 | the kernel: x86_64 defconfig, `kvm_guest.config` and `equanticos.config` | kernel.org's signed `sha256sums.asc` |
| `glibc` | 2.44 | the C library and the dynamic loader | the same sha256 on two GNU mirrors |
| `gcc-runtime` | toolbox | `libgcc_s` and `libstdc++`, copied from the toolbox's compiler ([stage 0](Toolbox#stage-0)) | not downloaded |
| `busybox` | 1.38.0 | the shell and small tools, until each is replaced | busybox.net's published sha256 |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (libraries only, for now) | kernel.org's signed `sha256sums.asc` |
| `systemd` | 262.2 | init, udev, networkd, resolved, logind, sysupdate, systemd-boot, ukify; PAM sessions, loading libpam for a unit that names `PAMName=` | GitHub's tag archive; no published checksum, the same on two downloads |
| `expat` | 2.11.0 | an XML parser, for the bus launcher's configuration | signature by Sebastian Pipping, expat's maintainer; the sha256 matches GitHub's digest of the release asset |
| `dbus-broker` | 37 | the D-Bus system bus and each user's, with the bus configuration, the `dbus.socket` units and the `dbus` user | signature by David Rheinsberg, dbus-broker's maintainer; the sha256 matches GitHub's digest and the release's own `.sha256sum` |
| `libxcrypt` | 4.5.2 | libcrypt, password hashing, which glibc no longer ships and Linux-PAM's build needs | signature by Björn Esser, libxcrypt's maintainer, his key taken from the release and from his GitHub account; the sha256 matches GitHub's digest and the release's own `.sha256sum` |
| `linux-pam` | 1.7.4 | Linux-PAM, which opens the compositor's logind session; without `pam_unix` until passwords come | signature by Dmitry V. Levin, a Linux-PAM maintainer; the sha256 matches GitHub's digest of the release asset |

## Compression, TLS and trust

| Recipe | Version | For | Source verified by |
|---|---|---|---|
| `zlib` | 1.4 | compression | zlib.net's published sha256 |
| `xz` | 5.8.5 | compression | the same sha256 on GitHub's release and on SourceForge |
| `openssl` | 3.5.10 | TLS, the 3.5 long-term support line | OpenSSL's published sha256 |
| `curl` | 8.24.0 | HTTPS downloads for systemd-sysupdate | the same sha256 on curl.se and GitHub's release |
| `ca-certificates` | 2026-12-03 | Mozilla's CA set, as extracted by curl | curl.se's published sha256 |

## Update signatures (GnuPG)

| Recipe | Version | For | Source verified by |
|---|---|---|---|
| `libgpg-error` | 1.62 | GnuPG's error library | gnupg.org's published SHA1 |
| `libgcrypt` | 1.12.5 | GnuPG's cryptography | gnupg.org's published SHA1 |
| `libassuan` | 3.0.2 | GnuPG's IPC | gnupg.org's published SHA1 |
| `libksba` | 1.9.2 | X.509 and CMS for GnuPG | gnupg.org's published SHA1 |
| `npth` | 1.8 | GnuPG's threads | gnupg.org's published SHA1 |
| `gnupg` | 2.5.24 | `gpg`, which checks update manifests | gnupg.org's published SHA1 |

## Graphics and input

| Recipe | Version | For | Source verified by |
|---|---|---|---|
| `libdrm` | 2.4.134 | kernel modesetting, for Mesa (core library only) | signature by Simon Ser, the maintainer |
| `libffi` | 3.8.3 | calls whose signature is known only at run time, for libwayland | no checksum published; every file it shares with Debian's copy of the tagged tree is the same, apart from generated ones |
| `wayland` | 1.26.0 | libwayland-client, -server, -egl, -cursor: what C clients and Mesa's EGL are built on | published sha256 and a signature by Simon Ser |
| `wayland-protocols` | 1.50 | the protocols beyond the core (xdg-shell, linux-dmabuf...), as XML | published sha256 and a signature by Daniel Stone |
| `llvm-native` | 23.1.7 | LLVM's tools for the build machine, never in an image: `llvm-tblgen` and `llvm-min-tblgen` for LLVM's own cross build, and an `llvm-config` that describes the x86_64 LLVM, which is how Mesa's build finds it | signature by Douglas Yung, an LLVM release manager, against the keys at releases.llvm.org; the sha256 matches GitHub's digest of the release asset |
| `llvm` | 23.1.7 | LLVM for x86_64, as one shared library (`libLLVM`) with the X86 target only, for llvmpipe | the same tarball as `llvm-native` |
| `mesa` | 26.3.2 | GBM, EGL and OpenGL ES, with llvmpipe (and `kms_swrast` on displays no GPU driver claims), and EGL's Wayland platform for clients | signature by Dylan Baker, Mesa's release manager |
| `libevdev` | 1.14.0 | evdev devices for libinput | signature by Peter Hutterer |
| `mtdev` | 1.1.7 | multitouch protocol A devices for libinput | no checksum published; the same sha256 on bitmath.org and Debian's copy |
| `libinput` | 1.32.0 | keyboards, mice, touchpads, tablets | signed git tag by Peter Hutterer; the archive holds the tagged tree |
| `libxkbcommon` | 1.13.1 | keymaps | unsigned tag; the archive's tree matched Debian's `orig` tarball |
| `xkeyboard-config` | 2.48 | the keyboard layouts libxkbcommon reads | signature by Sergey Udaltsov |
| `seatd` | 0.9.3 | libseat, through logind only | unsigned tag; the same commit on sr.ht and the GitHub mirror, and the archive holds its tree |
| `eqos-desktop` | 0.1.0 | `eqos-compositor`, its unit and PAM service, and `probe-client` ([Graphics](Graphics)) | built from `desktop/` in this repository; crates pinned by `Cargo.lock` |
| `font-inter` | 4.1 | Inter, the interface's typeface: its static TrueType Regular, Medium, SemiBold and Bold | no checksum published; the sha256 Homebrew's `font-inter` cask and Arch Linux's `inter-font` package both record for the same URL |
| `eqos-probes` | 1 | `probe-gl` and `probe-dmabuf`, the C clients of the desktop test ([Graphics](Graphics#the-proof)) | built from the recipe's folder |

## Kernel configuration

`recipes/linux/equanticos.config` is merged on top of `x86_64_defconfig` and `kvm_guest.config`. The
recipe fails if Kconfig drops any of its options:

| Group | Options |
|---|---|
| initramfs boot on a serial console | `BLK_DEV_INITRD`, `RD_GZIP`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `TMPFS`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` |
| virtual machines | `VIRTIO_PCI`, `VIRTIO_BLK`, `VIRTIO_NET`, `VIRTIO_CONSOLE` |
| UEFI | `EFI`, `EFI_STUB` |
| what systemd needs | `CGROUPS`, `MEMCG`, `FHANDLE`, `AUTOFS_FS`, `INOTIFY_USER`, `SIGNALFD`, `TIMERFD`, `EPOLL`, `UNIX`, `PROC_FS`, `SYSFS`, `TMPFS_POSIX_ACL`, `TMPFS_XATTR`, `SECCOMP`, `SECCOMP_FILTER` |
| disk boot | `EFI_PARTITION`, `EFIVAR_FS`, `VFAT_FS`, `NLS_CODEPAGE_437`, `NLS_ISO8859_1`, `EXT4_FS`, `EROFS_FS`, `BLK_DEV_NVME`, `SATA_AHCI` |
| systemd credentials over SMBIOS | `DMI_SYSFS` |
| graphics | `DRM`, `DRM_VIRTIO_GPU` |
| input | `INPUT_EVDEV`, `VIRTIO_INPUT` |

## How a checksum is chosen

In order of preference:

1. A checksum the project publishes and signs (kernel.org's `sha256sums.asc`, for the kernel and
   util-linux).
2. A checksum the project publishes on its site (busybox, zlib, OpenSSL, gnupg.org's SHA1 list): the
   tarball must match it, and its sha256 is pinned.
3. A detached signature by a maintainer, checked with their key.
4. A signed git tag, with the archive's tree compared to the tagged tree.
5. With none of those, two independent copies that agree (two mirrors, or the project's archive and
   Debian's copy), and the comment says so.
