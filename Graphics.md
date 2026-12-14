# Graphics

> 🌐 This page in: **English** · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

The desktop is being built from the bottom up, and each layer is proved by what reaches the screen.
Today eQuanticOS has its own Wayland compositor: it shows a client's window, follows the pointer and
passes clicks and keys to the window under it, draws with OpenGL ES through Mesa (llvmpipe where no
GPU driver claims the display), and draws text in the interface's typeface. The shell comes next ([Roadmap](Roadmap)).

## The stack

| Layer | Component | Role |
|---|---|---|
| Display | the kernel's KMS, `virtio-gpu` in QEMU | modes, connectors, the buffers on screen |
| Drawing | Mesa: GBM, EGL, OpenGL ES, and llvmpipe on LLVM | buffers the display scans out, and drawing into them; llvmpipe where no GPU driver claims the display |
| Input | evdev, libevdev, mtdev, libinput | keyboards, mice, touchpads and tablets |
| Keymaps | libxkbcommon, xkeyboard-config | key codes into symbols, in every layout |
| Seat | libseat (seatd's builtin backend) | access to the display and input devices |
| Compositor | `eqos-compositor`, in Rust on [Smithay](https://github.com/Smithay/smithay) | windows, pointer, focus, the Wayland protocol |
| Clients | libwayland, Mesa's EGL on Wayland | what C clients and EGL are built on |
| Text | cosmic-text, and Inter under `/usr/share/fonts` | shaping, layout and rasterising, in the interface's typeface |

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

Mesa is built with llvmpipe, its software renderer: it compiles shaders to the CPU's own code with
LLVM (built from source, the X86 target only, one shared `libLLVM`) and spreads the drawing over
every core. On a display that no GPU driver claims, QEMU's virtio-gpu for one, GBM falls back to
`kms_swrast`, which draws with llvmpipe into dumb buffers: the compositor runs the same OpenGL ES
path in every test as it will on a GPU. GPU drivers (radeonsi first) come with real hardware.

A frame is drawn before it is shown. When the display can take the frame's fence (`IN_FENCE_FD`), the
kernel waits for it; when it cannot, as with virtio-gpu, the compositor waits for the frame itself
before handing it to KMS, as Smithay's `needs_sync()` asks. llvmpipe draws in threads, and without
that wait a window drawn last reached the screen as whatever was under it. The pointer is drawn into
the frame rather than on a cursor plane, because QEMU's screendump does not show virtio-gpu's cursor
plane, and a test that cannot see the pointer cannot prove it.

## Text

The compositor draws text with [cosmic-text](https://github.com/pop-os/cosmic-text), in Rust: rustybuzz
shapes a string, fontdb finds the faces under `/usr/share/fonts`, and swash rasterises the glyphs. The
COSMIC desktop draws its text with it on the same Smithay base. FreeType, HarfBuzz and fontconfig,
which GTK and Qt use, come with the first client toolkit.

The desktop image ships Inter (the `font-inter` recipe), the typeface the eQuantic Glass design
system names for the interface, as its static TrueType Regular, Medium, SemiBold and Bold.
JetBrains Mono, the design's monospaced face, comes with the first monospaced text.

The compositor's first text is a label, "eQuanticOS" in Inter SemiBold at 20 px, 24 px from the left
and bottom edges of the desktop, behind every window. It is rasterised once, into a picture the
renderer draws like the pointer. A system with no font at all still gets its desktop: nothing is
drawn where the label would be, and the compositor says so.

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
through llvmpipe (`renderer=gles:llvmpipe` in QEMU): it has no other renderer, and the test makes
sure. The GL client must have drawn with llvmpipe too: `boot-check` reports its renderer at the end of
the boot's last line (`gl=llvmpipe`), and the test requires it there. Then it drives
the compositor the way a person would, and reads every result back from the screen
([Testing](Testing#checking-the-screen)):

1. The compositor reports the label and the family the font system chose for it, and the test
   requires `font=Inter`, then compares the label's region of the screen with a reference picture,
   `images/desktop/golden/label.ppm`, pixel by pixel: another string, size, weight or face fails it.
2. `boot-check` starts three Wayland clients, one after the other, so each window is centred on top
   of the one before:
   - `probe-client`, in Rust, a 640x400 window in eQuantic green (`#80b85c`) in a wl_shm buffer;
   - `probe-dmabuf`, in C, a 480x300 window in eQuantic lime (`#acf27f`) in a dumb buffer it allocates
     on the display device and hands over through linux-dmabuf, so the dma-buf path is proved in QEMU
     too;
   - `probe-gl`, in C, a 320x200 window cleared to eQuantic blue (`#1f6fd1`) with OpenGL ES through
     EGL, which waits for a click.
3. The compositor reports each window with the kind of buffer it got, and the test requires
   `buffer=shm` for the first and `buffer=dmabuf` for the second. The GL client reports the renderer
   it drew with, its EGL config (`alpha`, and `visual`, the format of the
   buffers the compositor gets) and the pixel it read back from what it drew (`drawn`): when the
   screen disagrees, that line says which side is wrong.
4. When the GL window is on screen, forge takes a screenshot and checks the desktop (`#0f2540`) and the
   three windows, nested. Then it moves the pointer to the middle of the screen through QEMU's virtio
   tablet.
5. When the compositor reports the pointer moved, forge checks the white arrow at that spot and the GL
   window beside it, and clicks.
6. The click must reach the GL client, which prints where it landed in its window, and `boot-check`
   reports the boot clean.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe
  screen 1/7  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/7  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,200,640x400 buffer=shm
  screen 3/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,250,480x300 buffer=dmabuf
  screen 4/7  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,300,320x200 buffer=shm
  screen 5/7  1280x800, 8 pixels as expected (...), pointer to 0.5,0.5
          | EQUANTICOS_POINTER x=640 y=400
  screen 6/7  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=100
  screen 7/7  seen
  step 1/1  EQUANTICOS_BOOT_OK ... desktop=click-received gl=llvmpipe
  PASS
```

The check fails loudly: asked to find black under the arrow, the same test stops at the pointer's
step with `(642,406) is #ffffff, expected #000000`; with the label drawn Bold instead of SemiBold it
stops at the label's step with `748 of 8448 pixels differ`; and with no Inter in the image it names
the screen step that never came, while the compositor reports `font=none`. Without the compositor's
wait for a drawn frame, the GL window's step stops with `(512,320) is #acf27f, expected #1f6fd1`: the
client drew its blue (`drawn=#1f6fd1ff`), and the screen kept the window under it. Its first version, in milestone 5a, caught the
screenshot reading q35's default VGA instead of virtio-gpu; test boots with a display have no default
VGA since.

## The compositor's markers

In a test boot (`equanticos.test=1`) the compositor prints one line per fact the test checks; outside
tests it prints nothing:

| Line | When |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer>` | its first frame is on the screen |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | with its first frame: the label, the family the font system chose (`none` without fonts) and where it is |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf>` | a frame showing a new window is on the screen |
| `EQUANTICOS_POINTER x=<x> y=<y>` | a frame showing the pointer where input moved it is on the screen |

Each is printed at the vblank of the frame that shows it, not when the frame is drawn, so a
screenshot taken on the line shows what it says.
