# Graphics

> 🌐 This page in: **English** · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

The desktop is being built from the bottom up, and each layer is proved by what reaches the screen.
Today the bottom layer is done: pixels reach the display through kernel modesetting. The compositor
is the work in progress ([Roadmap](Roadmap)).

## Kernel modesetting

The kernel drives displays itself (**KMS**, kernel modesetting): it knows the connectors, their modes
and the buffers they scan out. `libdrm` is the only library between a program and it.

The kernel is built with `CONFIG_DRM` and `CONFIG_DRM_VIRTIO_GPU`, QEMU's display. The drivers for
real GPUs, amdgpu first, come with the hardware milestone, together with their firmware. The `linux`
recipe fails the build if Kconfig drops either option.

## The proof: kms-probe

`kms-probe` (`recipes/eqos-kms-probe`) is a C program of about 150 lines that uses libdrm alone:

1. It opens the first `/dev/dri/card*` with a connected display that has a mode.
2. It picks the connector's preferred mode and a CRTC that can drive it.
3. It creates a dumb buffer of that size, paints its four quadrants in fixed colours, and sets the
   mode with it.
4. It prints `EQUANTICOS_KMS_OK card=card0 connector=Virtual-1 mode=1280x800@75`, keeps the picture
   up for the seconds it was given, and restores what was there.

| Quadrant | Colour |
|---|---|
| top left | `#e0352b` |
| top right | `#2bb24c` |
| bottom left | `#1e5eff` |
| bottom right | `#f5f5f7` |

The `desktop` image runs it from `boot-check` (`/etc/equanticos/expect-display`), and its test reads
the screen back: when `EQUANTICOS_KMS_OK` reaches the console, forge takes a screenshot of the
virtio-gpu display through QMP and fails unless each quadrant shows its colour
([Testing](Testing#checking-the-screen)).

```bash
./eqos test desktop
```

```
  screen  1280x800, 4 pixels as expected (/eqos/out/images/desktop/screen.ppm)
  step 1/1  EQUANTICOS_BOOT_OK ... display=Virtual-1:1280x800@75
  PASS
```

The check has already earned its place: its first run found the screenshot black and 720x400,
because q35's default VGA was the screen QEMU showed, not the virtio-gpu the probe drew on. Test
boots with a display now have no default VGA.

## What comes next

The compositor is eQuanticOS's own, written in Rust on [Smithay](https://github.com/Smithay/smithay):
the screen, windows, input and animation are where the quality of the system is felt, and owning them
is what lets the eQuantic Glass design system be more than a theme. It starts with software
rendering (pixman on dumb buffers), input through libinput, keymaps through xkbcommon and seat
access through libseat, so the whole path can be proved before GPU acceleration (Mesa) arrives. Its
test will draw a window from a real Wayland client, move the pointer through QEMU and click, and read
each result back from the screen.
