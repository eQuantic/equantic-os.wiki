# Project Roadmap

> 🌐 This page in: **English** · [Português](Roadmap-pt-BR) · [Español](Roadmap-es) · [Français](Roadmap-fr) · [Deutsch](Roadmap-de)

What is **ahead**. What the system already does is documented on the other pages, and what each
milestone brought is in the [Changelog](Changelog).

## Now: the compositor (milestone 5b)

eQuanticOS's own Wayland compositor, in Rust on [Smithay](https://github.com/Smithay/smithay). The
first step is a compositor that runs on the bare kernel interfaces and is proved end to end in a test
boot:

- the display through KMS, drawn in software with pixman on dumb buffers;
- input through libinput, keymaps through xkbcommon and xkeyboard-config, devices through libseat;
- a real Wayland client drawing a window;
- a test that reads the window back from the screen, moves the pointer and clicks through QEMU, and
  checks that the cursor moved and the click reached the client.

The libraries under it are already built: pixman, libevdev, mtdev, libinput, libxkbcommon,
xkeyboard-config and seatd. forge is gaining Rust recipes, cross-compiled against the target's
standard library.

## Then: the desktop

- **GPU rendering**: Mesa, with radeonsi for AMD hardware and llvmpipe as the software fallback.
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
