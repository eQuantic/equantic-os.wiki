# Forge

> 🌐 This page in: **English** · [Português](Forge-pt-BR) · [Español](Forge-es) · [Français](Forge-fr) · [Deutsch](Forge-de)

**forge** is the eQuanticOS build tool, written in Rust, in `forge/`. It builds recipes into
packages, assembles packages into images, boots images in QEMU and judges the result. `./eqos` builds
it and runs it inside the [toolbox](Toolbox); this page is how it is built inside.

## Modules

| File | Does |
|---|---|
| `main.rs` | the command line: `list`, `build`, `image`, `run`, `test` |
| `recipe.rs` | loads `recipes/*/recipe.toml`, checks dependencies, orders them, computes build keys |
| `build.rs` | builds one recipe: fetch, sysroot, toolchain files, the build script, the merged-`/usr` check, the package |
| `image.rs` | loads `image.toml`, assembles initramfs and disk images, builds update releases |
| `boot.rs` | runs QEMU: interactive, single-boot tests, scenarios with the update server |
| `display.rs` | runs the screen steps through QMP: reads the screen back and checks pixels, moves the pointer, clicks |
| `keys.rs` | development signing keys, manifest signatures, the test CA |
| `util.rs` | small shared helpers: running commands, hashing, unpacking |

## Where it works

forge runs from the repository root (or `FORGE_ROOT`). It writes:

| Path | What |
|---|---|
| `out/sources/` | downloads, verified once |
| `out/pkgs/` | packages, `<name>-<key>.tar.zst` |
| `out/logs/` | each recipe's last build log |
| `out/images/` | assembled images, boot logs, screenshots, update releases |
| `out/keys/` | keys ([Updates](Updates#keys)) |
| `FORGE_WORK` | scratch space for builds and image assembly; `eqos` points it at a tmpfs |

Packages are zstd tarballs rather than folders because the host volume may be case-insensitive
(macOS's default), and the kernel headers have files whose names differ only in case. Everything that
needs case-sensitive names stays inside the tmpfs or inside a tarball.

## Building a recipe

For each recipe in dependency order, unless its package already exists:

1. **Fetch.** Download the source once into `out/sources/`, refuse it unless its sha256 matches, and
   unpack it with its top directory stripped (or copy it, when `unpack = false`). A `local` source is
   copied from the repository instead.
2. **Sysroot.** Unpack the package of every dependency, recursively, into a sysroot folder.
3. **Toolchain files.** Write `toolchain.env` and `meson-cross.ini`, both pointing at the cross
   compilers and the sysroot.
4. **Build.** Run the recipe's script under `bash -e -u -o pipefail` with the
   [variables](Recipes#what-the-build-script-gets), all output in `out/logs/<name>.log`. On failure,
   print the last 60 lines.
5. **Check.** Refuse reserved paths (`bin`, `sbin`, `lib`, `lib64`, `usr/sbin`, `usr/lib64`) unless
   the recipe is `filesystem`: remove them when empty, fail when they hold something.
6. **Pack.** Tar and zstd `DESTDIR` into the package.

The key is a sha256 of the recipe's files, its dependencies' keys and `FORGE_ABI`
([Recipes](Recipes#the-build-key)).

## Assembling an image

[Images](Images#how-an-image-is-assembled) and [Disk Layout](DiskLayout#how-the-disk-is-built)
describe the steps. Three details matter when changing them:

- A disk image refuses repart definitions with a bare `Type=usr` or `Type=root`, which would mean the
  build machine's architecture.
- `systemd-repart` runs with `TMPDIR` in the work tmpfs; by default it would write its temporary
  files into the container's own layer.
- Every overlay's shell scripts (`#!/bin/sh`) are checked with `sh -n` before they are copied, so a
  script that does not parse fails the image, not the boot.

## Booting and judging

`boot.rs` builds one QEMU command line for every use: q35, `-cpu max`, 1 GiB, two CPUs,
`-nographic` with the serial console on stdio. A disk image adds OVMF's code and a copy of its
variable store, the disk as virtio, SMBIOS strings for credentials and extra command line, and
`-snapshot` for tests. A test with screen steps adds virtio-gpu, `-vga none`, a virtio tablet and
keyboard, and a QMP socket.

`watch` reads stdout and stderr line by line, writes each to the log, fails at once on a `fail`
text, advances through the expected steps in order, runs each screen step when its line appears,
and requires QEMU to exit cleanly after the last step, with every screen step done. A timeout names
the step it was waiting for.

For scenarios, forge first builds each release (an erofs `/usr` with the release's overlays and its
UKI), writes `SHA256SUMS`, signs it with the scenario's key, optionally corrupts each `/usr` image,
and serves the folder over HTTPS from a small Python server on port 8443 for the length of the
scenario.

## Keys

`keys.rs` makes keys on first use and keeps their secret halves in `out/keys/` with mode 0600. gpg runs
with a home in the work tmpfs, made fresh from the exported key each time, so no agent socket or
keyring stays on the host disk. It signs with ed25519 keys and exports public keyrings for images.
The test CA and the server certificate are P-256, made with openssl, the certificate valid for the IP
`10.0.2.2`.
