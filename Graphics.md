# Graphics

> 🌐 This page in: **English** · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

The desktop is being built from the bottom up, and each layer is proved by what reaches the screen.
Today eQuanticOS has its own Wayland compositor: it shows a client's window, follows the pointer and
passes clicks and keys to the window under it. It draws in software for now; GPU rendering is next
([Roadmap](Roadmap)).

## The stack

| Layer | Component | Role |
|---|---|---|
| Display | the kernel's KMS, `virtio-gpu` in QEMU | modes, connectors, the buffers on screen |
| Drawing | pixman, into dumb buffers | software rendering, until Mesa |
| Input | evdev, libevdev, mtdev, libinput | keyboards, mice, touchpads and tablets |
| Keymaps | libxkbcommon, xkeyboard-config | key codes into symbols, in every layout |
| Seat | libseat (seatd's builtin backend) | access to the display and input devices |
| Compositor | `eqos-compositor`, in Rust on [Smithay](https://github.com/Smithay/smithay) | windows, pointer, focus, the Wayland protocol |

The kernel is built with `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` and
`CONFIG_VIRTIO_INPUT`. The drivers for real GPUs, amdgpu first, come with the hardware milestone,
together with their firmware.

## The compositor

`eqos-compositor` is eQuanticOS's own, in `desktop/compositor`: the screen, windows, input and
animation are where the quality of the system is felt, and owning them is what lets the eQuantic
Glass design system be more than a theme. It is built by the `eqos-desktop` recipe, which compiles
the `desktop/` Cargo workspace from this repository for x86_64.

What it does today:

- **Screen.** It takes the first connected display through libseat, sets its preferred mode, and
  draws each frame with pixman into one of a small swapchain of dumb buffers, shown by an atomic
  commit and then page flips. A frame waits for the previous one's vblank, and clients get their
  frame callbacks when it comes. Damage tracking redraws only what changed.
- **Windows.** wl_compositor, wl_shm, xdg-shell, wl_seat, wl_data_device and wl_output. A new window
  is centred on the screen, raised and given the keyboard. A click raises the window under the
  pointer and focuses it.
- **Input.** libinput through the seat: relative and absolute pointer motion, buttons, scrolling and
  keys, with a keymap from xkeyboard-config. The pointer is an arrow the compositor draws itself.

It runs as `eqos-compositor.service`, a `Type=notify` unit: systemd considers it started once its
first frame is on the screen, so a boot that reaches `running` has a desktop. Clients find it at
`/run/equanticos-desktop/wayland-0`.

Without Mesa there is no GBM, so Smithay's `DrmCompositor` (which needs it) is not used yet: the
compositor's `screen.rs` drives the KMS surface and the swapchain itself. That module is what the GPU
path replaces.

## The proof

The `desktop` image's test drives the compositor the way a person would, and reads every result back
from the screen ([Testing](Testing#checking-the-screen)):

1. `boot-check` starts `probe-client`, a Wayland client that shows a 640x400 window in eQuantic
   green (`#80b85c`) and waits for a click.
2. When the compositor reports the window on screen, forge takes a screenshot and checks the desktop
   (`#0f2540`) and the window, centred. Then it moves the pointer to the middle of the screen through
   QEMU's virtio tablet.
3. When the compositor reports the pointer moved, forge checks the white arrow at that spot and the
   window beside it, and clicks.
4. The click must reach the client, which prints where it landed in its window, and `boot-check`
   reports the boot clean.

```bash
./eqos test desktop
```

```
  screen 1/3  1280x800, 4 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 2/3  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_CLIENT_CLICK button=272 x=320 y=200
  screen 3/3  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

The check fails loudly: asked to find black under the arrow, the same test stops at step 2 with
`(642,406) is #ffffff, expected #000000`. Its first version, in milestone 5a, caught the screenshot
reading q35's default VGA instead of virtio-gpu; test boots with a display have no default VGA since.

## The compositor's markers

In a test boot (`equanticos.test=1`) the compositor prints one line per fact the test checks; outside
tests it prints nothing:

| Line | When |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0` | its first frame is on the screen |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h>` | a frame showing a new window is on the screen |
| `EQUANTICOS_POINTER x=<x> y=<y>` | a frame showing the pointer where input moved it is on the screen |

Each is printed at the vblank of the frame that shows it, not when the frame is drawn, so a
screenshot taken on the line shows what it says.
