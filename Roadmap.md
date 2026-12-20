# Project Roadmap

> 🌐 This page in: **English** · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

What is **ahead**. What the system already does is documented on the other pages, and what each
milestone brought is in the [Changelog](Changelog).

## Now: the desktop

- **Text for the clients**: FreeType, HarfBuzz and fontconfig, with the first client toolkit, and
  JetBrains Mono with the first monospaced text.
- **The shell**: the rest of the eQuantic Glass design system in the compositor, after the window
  frames, the top bar, the windows' corners and shadows, resizing from the edges, the dock, and
  snapping to the screen's edges with magnetic edges, snap assist and shared edges, the glass with
  its adaptive tint, and the window menu: the glass's other effects, HiDPI (2x and fractional
  scales), the window menu's full screen and keyboard, the system menu, app menus and status icons,
  pinned apps and app icons in the dock, the launcher and notifications.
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
