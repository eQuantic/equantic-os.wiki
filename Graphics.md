# Graphics

> 🌐 This page in: **English** · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

The desktop is being built from the bottom up, and each layer is proved by what reaches the screen.
Today eQuanticOS has its own Wayland compositor: it shows a client's window, follows the pointer and
passes clicks and keys to the window under it, and draws with OpenGL ES through Mesa. Clients drawing
with the GPU themselves come next ([Roadmap](Roadmap)).

## The stack

| Layer | Component | Role |
|---|---|---|
| Display | the kernel's KMS, `virtio-gpu` in QEMU | modes, connectors, the buffers on screen |
| Drawing | Mesa: GBM, EGL, OpenGL ES | buffers the display scans out, and drawing into them; softpipe underneath for now |
| Input | evdev, libevdev, mtdev, libinput | keyboards, mice, touchpads and tablets |
| Keymaps | libxkbcommon, xkeyboard-config | key codes into symbols, in every layout |
| Seat | libseat (seatd's builtin backend) | access to the display and input devices |
| Compositor | `eqos-compositor`, in Rust on [Smithay](https://github.com/Smithay/smithay) | windows, pointer, focus, the Wayland protocol |
| Clients | libwayland, Mesa's EGL on Wayland | what C clients and EGL are built on |

The kernel is built with `CONFIG_DRM`, `CONFIG_DRM_VIRTIO_GPU`, `CONFIG_INPUT_EVDEV` and
`CONFIG_VIRTIO_INPUT`. The drivers for real GPUs, amdgpu first, come with the hardware milestone,
together with their firmware.

## The compositor

`eqos-compositor` is eQuanticOS's own, in `desktop/compositor`: the screen, windows, input and
animation are where the quality of the system is felt, and owning them is what lets the eQuantic
Glass design system be more than a theme. It is built by the `eqos-desktop` recipe, which compiles
the `desktop/` Cargo workspace from this repository for x86_64.

What it does today:

- **Screen.** It takes the first connected display through libseat and sets its preferred mode.
  GBM allocates buffers the display can scan out, EGL and OpenGL ES draw into them, and Smithay's
  `DrmCompositor` keeps the swapchain, redraws only what changed and flips. A frame waits for the
  previous one's vblank, and clients get their frame callbacks when it comes.
- **Windows.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, wl_seat, wl_data_device and wl_output. A new window
  is centred on the screen, raised and given the keyboard. A click raises the window under the
  pointer and focuses it.
- **Input.** libinput through the seat: relative and absolute pointer motion, buttons, scrolling and
  keys, with a keymap from xkeyboard-config. The pointer is an arrow the compositor draws itself.

It runs as `eqos-compositor.service`, a `Type=notify` unit: systemd considers it started once its
first frame is on the screen, so a boot that reaches `running` has a desktop. Clients find it at
`/run/equanticos-desktop/wayland-0`.

Mesa is built with softpipe only, for now. On a display that no GPU driver claims, QEMU's
virtio-gpu for one, GBM falls back to `kms_swrast`, which draws with softpipe into dumb buffers: the
compositor runs the same OpenGL ES path in every test as it will on a GPU. The pointer is drawn into
the frame rather than on a cursor plane, because QEMU's screendump does not show virtio-gpu's cursor
plane, and a test that cannot see the pointer cannot prove it.

## Clients

A Wayland client hands the compositor its window's contents in a buffer, in one of two ways, and the
compositor takes both:

- **wl_shm**: pixels in shared memory, drawn by the CPU. The compositor uploads them into OpenGL ES.
- **linux-dmabuf**: a buffer on the GPU, handed over as a dma-buf file descriptor, which the compositor
  imports into OpenGL ES without copying. The compositor advertises the formats its renderer can read
  and the device to allocate them on (the render node).

Clients that draw with OpenGL ES do it through Mesa's EGL and its Wayland platform, on libwayland.
In QEMU, Mesa has no driver for virtio-gpu's render node, so an EGL client falls back to software
and sends wl_shm buffers (Mesa says `failed to create dri2 screen` on the console as it does). On a
GPU it sends dma-bufs.

## The proof

The `desktop` image's test first requires the compositor to report that it draws with OpenGL ES
(`renderer=gles:softpipe` in QEMU): it has no other renderer, and the test makes sure. Then it drives
the compositor the way a person would, and reads every result back from the screen
([Testing](Testing#checking-the-screen)):

1. `boot-check` starts three Wayland clients, one after the other, so each window is centred on top
   of the one before:
   - `probe-client`, in Rust, a 640x400 window in eQuantic green (`#80b85c`) in a wl_shm buffer;
   - `probe-dmabuf`, in C, a 480x300 window in eQuantic lime (`#acf27f`) in a dumb buffer it allocates
     on the display device and hands over through linux-dmabuf, so the dma-buf path is proved in QEMU
     too;
   - `probe-gl`, in C, a 320x200 window cleared to eQuantic blue (`#1f6fd1`) with OpenGL ES through
     EGL, which waits for a click.
2. The compositor reports each window with the kind of buffer it got, and the test requires
   `buffer=shm` for the first and `buffer=dmabuf` for the second.
3. When the GL window is on screen, forge takes a screenshot and checks the desktop (`#0f2540`) and the
   three windows, nested. Then it moves the pointer to the middle of the screen through QEMU's virtio
   tablet.
4. When the compositor reports the pointer moved, forge checks the white arrow at that spot and the GL
   window beside it, and clicks.
5. The click must reach the GL client, which prints where it landed in its window, and `boot-check`
   reports the boot clean.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:softpipe
  screen 1/6  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 2/6  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 3/6  seen
          | EQUANTICOS_GL_SHOWN renderer=softpipe linux-dmabuf=yes
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 4/6  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 5/6  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 6/6  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received
  PASS
```

The check fails loudly: asked to find black under the arrow, the same test stops at the pointer's
step with `(642,406) is #ffffff, expected #000000`. Its first version, in milestone 5a, caught the
screenshot reading q35's default VGA instead of virtio-gpu; test boots with a display have no default
VGA since.

## The compositor's markers

In a test boot (`equanticos.test=1`) the compositor prints one line per fact the test checks; outside
tests it prints nothing:

| Line | When |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | its first frame is on the screen |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | a frame showing a new window is on the screen |
| `EQUANTICOS_POINTER x=<x> y=<y>` | a frame showing the pointer where input moved it is on the screen |

Each is printed at the vblank of the frame that shows it, not when the frame is drawn, so a
screenshot taken on the line shows what it says.
