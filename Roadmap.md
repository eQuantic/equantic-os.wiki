# Project Roadmap

> 🌐 This page in: **English** · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

What is **ahead**. What the system already does is documented on the other pages, and what each
milestone brought is in the [Changelog](Changelog).

## Now: clients on the GPU (milestone 6b)

The compositor draws with OpenGL ES through Mesa ([Graphics](Graphics)). Next, its clients:

- **Mesa's Wayland platform** (wayland, wayland-protocols), so a client can draw with EGL into its
  own window, and **linux-dmabuf** in the compositor, so it shows those buffers without copying them.
- **llvmpipe**, Mesa's faster software renderer, as the fallback on machines without a supported
  GPU; it needs LLVM, built from source.
- **A test** with a client drawing through EGL, read back from the screen.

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
- **Real GPU, Wi-Fi, audio and power management**: amdgpu with its firmware and Mesa's radeonsi,
  then the rest, each with a test on the hardware it supports.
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
