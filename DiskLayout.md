# Disk Layout

> 🌐 This page in: **English** · [Português](DiskLayout-pt-BR) · [Español](DiskLayout-es) · [Français](DiskLayout-fr) · [Deutsch](DiskLayout-de)

`./eqos image disk` writes `out/images/disk/disk.raw`, a GPT disk that boots like a sealed-system
OS: the OS is one read-only image, and the machine's own data lives apart from it.

| Partition | GPT type | Filesystem | Size | Holds |
|---|---|---|---|---|
| ESP (`ESP`) | `esp` | vfat | 512M | systemd-boot and one UKI per installed version |
| usr slot A (`equanticos_<version>`) | `usr-x86-64` | erofs, read-only | 1G | `/usr`: the whole OS |
| usr slot B (`_empty`) | `usr-x86-64` | none yet | 1G | where the next version gets written |
| root (`equanticos-root`) | `root-x86-64` | ext4 | 512M | `/etc`, `/var`, `/home` |

## Why /usr is a partition

Everything the OS ships is under `/usr`: programs, libraries, units, default configuration, the CA
bundle, the key that signs updates. Making it a separate, read-only, compressed filesystem gives:

- **A version is one file.** A release is the `/usr` image plus its UKI, written whole and checked
  whole. There is no package manager state to drift.
- **Nothing changes the OS behind its back.** erofs is read-only by design; a running system cannot
  modify the image it booted from.
- **Two versions side by side.** With two slots, a new version is written into the one not running
  and booting it is a choice made at the boot loader. The old one stays bootable until the new one
  has proved itself ([Updates](Updates)).

The root partition keeps only what is the machine's own: `/etc` for local configuration over the
defaults in `/usr`, `/var` for state, `/home` for people's files. An update never writes there.

## How the disk is built

The partitions are defined in `images/disk/repart.d/` and written by **systemd-repart**, offline,
without root or loop devices:

```ini
# /usr slot A: the version this image ships, read-only.
[Partition]
Type=usr-x86-64
Label=equanticos_@VERSION@
Format=erofs
CopyFiles=/usr:/
ReadOnly=yes
SizeMinBytes=1G
SizeMaxBytes=1G
```

forge fills `@VERSION@` with the image's version (`[disk] version` in `image.toml`). The type must
name the architecture: a bare `Type=usr` means the build machine's (arm64 on an Apple Silicon host),
and forge refuses it.

Before repart runs, forge assembles one version of the OS:

1. Unpacks the packages and overlays into a tree, appends `IMAGE_ID` and `IMAGE_VERSION` to
   `os-release`, and puts the release key's public half in `/usr/lib/systemd/import-pubring.pgp`.
2. Moves `/usr` out of the tree: it becomes slot A. The rest becomes the root partition, with empty
   `/usr` and `/efi` mount points.
3. Builds the initrd from `[disk] initrd_packages` and `images/disk/initrd-overlay/`.
4. Fills the ESP: systemd-boot as `EFI/BOOT/BOOTX64.EFI`, `images/disk/esp/` (the loader
   configuration), and the UKI built by our systemd's `ukify`.

The ESP is 512M because a FAT32 filesystem needs enough clusters for firmware to read it; at 256M it
came out too small and OVMF ignored it.

## Booting it

```bash
./eqos test disk
```

```bash
./eqos run disk
```

A test boot uses `-snapshot`: the disk stays as built. `run` boots it for real, and what changes
(the root partition, a second version in slot B, boot counters) stays.
