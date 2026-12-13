# Project Roadmap

> 🌐 This page in: **English** · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

What is **ahead**. What the system already does is documented on the other pages, and what each
milestone brought is in the [Changelog](Changelog).

## Now: GPU rendering (milestone 6)

The compositor draws in software today ([Graphics](Graphics)). Next, Mesa:

- **GBM and EGL**, so the compositor moves to Smithay's `DrmCompositor` with a GLES renderer, and
  clients can draw with the GPU (linux-dmabuf).
- **llvmpipe** as the software fallback, so the same path runs in QEMU and on a machine without a
  supported GPU; **radeonsi** for AMD hardware.
- **A test** that still reads the screen back, now with a client drawing through EGL.

## Then: the desktop

- **Fonts and text**: FreeType, HarfBuzz, fontconfig.
- **D-Bus and logind**: sessions, seats and the services desktops expect.
- **The shell**: the eQuantic Glass design system applied to the compositor, panels, launcher and
  notifications.
- **Onboarding**: the first-boot experience in place of `systemd-firstboot`.
- **A login**: `agetty` and a real login, in place of the development shell on the console.

## Hardware

- **Reference hardware**: common notebooks and PCs first, AMD first, to validate the idea; then a
  small, fixed list the quality is promised on.
- **Real GPU, Wi-Fi, audio and power management**: amdgpu with its firmware, then the rest, each with
  a test on the hardware it supports.
- **Install to disk**: from a live image to an internal disk, and growing the root partition on first
  boot with systemd-repart.

## Releases

- **A release key kept off developer machines**, signing in the release pipeline; images ship its
  public half instead of the development key.
- **`updates.equantic.tech`**: the real update server.
- **When updates run**: how a person is told, and asked, before the machine installs a version and
  reboots.
- **Secure Boot**: signed UKIs and systemd-boot.

## The toolchain

- **GCC built from source**, replacing the toolbox's compiler and `gcc-runtime` (the end of
  [stage 0](Toolbox#stage-0)).
- **A smaller initrd**: only what finding and mounting root and `/usr` needs.
- **util-linux's programs**, replacing busybox's.
