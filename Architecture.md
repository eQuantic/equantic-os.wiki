# Architecture Overview

> 🌐 This page in: **English** · [Português](Architecture-pt-BR) · [Español](Architecture-es) · [Français](Architecture-fr) · [Deutsch](Architecture-de)

## The idea

eQuanticOS aims at the quality people expect from macOS on hardware people already have. Two
choices follow from that aim, and most of this wiki is about them:

- **A base of our own, built from source.** Every component is built here from a pinned, verified
  source, with the options chosen for this system, and nothing inherited from another
  distribution's decisions. When something misbehaves, the cause is in this repository.
- **A sealed system, updated whole.** The OS is one read-only image that is replaced, never patched
  in place. A machine runs a version that was built and tested as a whole, and can always go back to
  the one before.

The work starts on common notebooks and PCs (AMD first), to validate the idea, and narrows to a small
set of reference hardware, which is how the quality bar becomes reachable.

## The pieces

```
recipes/   ──forge build──▶  out/pkgs/*.tar.zst  ──forge image──▶  out/images/<image>/
  one folder                    one package per                    initramfs, or a GPT
  per component                 recipe and key                     disk with A/B /usr
                                                                         │
                                                                   forge test
                                                                         ▼
                                                          QEMU boot: serial markers,
                                                          screenshots, update scenarios
```

| Part | Where | Page |
|---|---|---|
| **Recipes**: how each component is built | `recipes/<name>/` | [Recipes](Recipes) |
| **Images**: which packages make a system, and its files on top | `images/<name>/` | [Images](Images) |
| **forge**: builds recipes, assembles images, boots and tests them | `forge/` (Rust) | [Forge](Forge) |
| **The toolbox**: the container every build runs in | `toolbox/Containerfile` | [Toolbox](Toolbox) |
| **`eqos`**: runs forge in the toolbox from the host | `eqos` | [Commands](Commands) |

## The system it builds

| Layer | Component | Page |
|---|---|---|
| Firmware to kernel | UEFI, systemd-boot, a UKI per version | [Boot Process](BootProcess) |
| Storage | GPT: ESP, two erofs `/usr` slots, ext4 root | [Disk Layout](DiskLayout) |
| Kernel | Linux 7.3, our configuration on top of x86_64 defconfig | [Packages](Packages) |
| C library | glibc 2.44 | [Packages](Packages) |
| Init and services | systemd 262 | [Boot Process](BootProcess) |
| Updates | systemd-sysupdate, signed manifests, boot counting | [Updates and Rollback](Updates) |
| Network | systemd-networkd, systemd-resolved, curl and OpenSSL | [Network and Trust](NetworkAndTrust) |
| Display and input | KMS, Mesa (GBM, EGL, OpenGL ES), libinput, xkbcommon, libseat through logind; `eqos-compositor`, our own, in Rust, in a logind session | [Graphics](Graphics) |

## Principles

**The proof is a boot.** Compiling proves little about an OS. Every image has a test that boots it
and passes only on what the image reports about itself: that systemd reached `running` with no
failed unit, that `/usr` is the erofs slot it should be, that the screen shows what was drawn. A
change is done when its image's test passes.

**Fail loudly.** The defects that cost most are the ones that build fine: an option Kconfig dropped, a
feature configure disabled because it could not find a library, a binary linked against the build
machine's libraries. Recipes check for them at the end of the build, and tests check facts, not exit
codes.

**Verified sources.** Every source is pinned by sha256, and the recipe says where that checksum came
from: a signed or published checksum, a signed tag, or two mirrors that agree.

**Cross-compiled, never emulated.** Builds run natively on the host's architecture and cross-compile
to x86_64. A build never runs a target binary, which keeps it fast on an arm64 laptop and honest
about what is built for where.

**Owned where it matters.** Where a layer defines how the system feels (the compositor, the shell,
onboarding), it is ours. Where a layer is infrastructure done well elsewhere (the kernel, systemd,
libinput), we build it from source and configure it, and do not fork it.

## Stage 0

Two things still come from the toolbox rather than from recipes:

- **The compiler.** The cross GCC is Debian's, and `gcc-runtime` copies its `libgcc_s` and
  `libstdc++` into the image instead of building them.
- **The image tools.** systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat and systemd-sysusers write
  filesystems on the build machine. None of them ships in the image.

Both are on the [Roadmap](Roadmap): the toolchain will be built from source like everything else.
