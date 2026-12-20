# Toolbox

> 🌐 This page in: **English** · [Português](Toolbox-pt-BR) · [Español](Toolbox-es) · [Français](Toolbox-fr) · [Deutsch](Toolbox-de)

The **toolbox** is the container every build, image and boot runs in, defined in
`toolbox/Containerfile`. It is why the host needs nothing but Docker.

## What it is

A Debian trixie image, running natively on the host's architecture (arm64 on Apple Silicon), with:

| Group | Packages |
|---|---|
| Cross compilers to x86_64 | `gcc-x86-64-linux-gnu`, `g++-x86-64-linux-gnu`, `binutils-x86-64-linux-gnu` |
| Build systems and their tools | `build-essential`, `meson`, `ninja-build`, `cmake`, `pkgconf`, `bison`, `flex`, `gawk`, `perl`, `python3`, `gperf`, `texinfo`, `bc` |
| systemd's build | `python3-jinja2`, `python3-pyelftools`, `python3-pefile` |
| Mesa's build | `python3-mako`, `python3-yaml`, `python3-packaging` |
| Wayland code generation | `wayland-scanner`, built in the Containerfile from the same tarball as `recipes/wayland` (with `libexpat1-dev`) |
| Image tools | `systemd-repart`, `systemd-standalone-sysusers`, `erofs-utils`, `e2fsprogs`, `dosfstools`, `mtools`, `fdisk` |
| Booting | `qemu-system-x86`, `ovmf` |
| Keys and TLS | `gnupg`, `openssl` |
| The kernel's host tools | `libelf-dev`, `libssl-dev` |
| Rust, for forge and for recipes | `cargo`, `rustc`, and `libstd-rust-dev:amd64`, the standard library for x86_64 targets (amd64 is added as a foreign architecture for it alone) |
| Archives and downloads | `cpio`, `xz-utils`, `bzip2`, `zstd`, `gzip`, `file`, `rsync`, `curl`, `ca-certificates`, `git` |

Cross builds that generate Wayland code (wayland itself, Mesa) need a `wayland-scanner` of the same
version as the libwayland they build against, so the toolbox builds its own from the release the
`wayland` recipe uses, checked against the same sha256. The `wayland` recipe fails if the two
versions part.

## How eqos runs it

```bash
./eqos test base
```

1. The toolbox image is tagged `equanticos-toolbox:<first 12 hex of the Containerfile's sha256>`.
   When the Containerfile changes, the tag changes and `eqos` builds the new image; nothing else
   triggers a rebuild.
2. The container mounts the repository at `/eqos` and a **12 GB tmpfs** at `/work`
   (`EQOS_WORK_SIZE` changes it). Builds and image assembly happen in the tmpfs: it is fast,
   case-sensitive, and takes no disk space.
3. Cargo's home and target live under `out/`, so forge compiles once and stays compiled. In a git
   worktree, `out/` is the main checkout's, mounted in its place, so a worktree reuses every package
   already built. Its forge is its own, under `out/cargo-target-worktrees/<name>`: every tree
   mounts at `/eqos`, and one shared build would let cargo take one tree's forge for another's.
4. For `run --display` alone, it publishes the toolbox's VNC port, 5900, on the host's `127.0.0.1`,
   never its other addresses, at `EQOS_VNC_PORT`: 5901 by default, since the Mac's own Screen
   Sharing listens on 5900. No other command publishes a port, so two tests, or a test and a run,
   never compete for one.
5. It runs `cargo build --release` for forge, then forge with the arguments given to `eqos`.

## Cross-compiling

The toolbox never runs a target binary. Recipes build with the x86_64 cross compilers against a
sysroot of our own packages ([Recipes](Recipes#what-the-build-script-gets)), and QEMU runs the
result in full-system emulation. On an x86_64 host the same holds: the toolbox is x86_64 there, and
builds still go through the cross compilers and the sysroot, so the result is the same.

## Stage 0

The toolbox's GCC is Debian's, and `gcc-runtime` copies its `libgcc_s` and `libstdc++` into images. Until GCC is
built from source too, the compiler's version is part of every image: bumping the toolbox's Debian
release means rebuilding everything, which `FORGE_ABI` exists for.

## Housekeeping

Each Containerfile change leaves the previous toolbox image behind (1.5 to 2 GB). Remove the old
ones:

```bash
docker images equanticos-toolbox
```

```bash
docker rmi equanticos-toolbox:<old tag>
```
