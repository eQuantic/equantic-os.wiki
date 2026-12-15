# Graphics

> 🌐 This page in: **English** · [Português](Graphics-pt-BR) · [Español](Graphics-es) · [Français](Graphics-fr) · [Deutsch](Graphics-de)

The desktop is being built from the bottom up, and each layer is proved by what reaches the screen.
Today eQuanticOS has its own Wayland compositor: it shows clients' windows in frames of its own,
whose titlebars move, close, maximise and restore them, follows the pointer and passes clicks and
keys to the window under it, draws with OpenGL ES through Mesa (llvmpipe where no GPU driver claims
the display), draws text in the interface's typeface, and draws the top bar with the active app and
the clock. The rest of the shell comes next ([Roadmap](Roadmap)).

## The stack

| Layer | Component | Role |
|---|---|---|
| Display | the kernel's KMS, `virtio-gpu` in QEMU | modes, connectors, the buffers on screen |
| Drawing | Mesa: GBM, EGL, OpenGL ES, and llvmpipe on LLVM | buffers the display scans out, and drawing into them; llvmpipe where no GPU driver claims the display |
| Input | evdev, libevdev, mtdev, libinput | keyboards, mice, touchpads and tablets |
| Keymaps | libxkbcommon, xkeyboard-config | key codes into symbols, in every layout |
| Seat | logind, through libseat; dbus-broker's system bus; Linux-PAM | the compositor's session on seat0, and access to the display and input devices |
| Compositor | `eqos-compositor`, in Rust on [Smithay](https://github.com/Smithay/smithay) | windows and their frames, pointer, focus, the Wayland protocol |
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
- **Windows.** wl_compositor, wl_shm, linux-dmabuf, xdg-shell, xdg-decoration, wl_seat, wl_data_device and
  wl_output. A new window is centred on the screen with its titlebar, raised and given the keyboard,
  and its client is told it is active. A click raises the window under the pointer and focuses it;
  when the focused window closes, the window on top takes the keyboard.
- **Input.** libinput through the seat: relative and absolute pointer motion, buttons, scrolling and
  keys, with a keymap from xkeyboard-config. The pointer is an arrow the compositor draws itself.
- **Session.** It runs in a logind session of type `wayland` on seat0 and VT 1. Its unit names a PAM
  service, `PAMName=eqos-compositor`, so systemd runs that stack before starting it, and Linux-PAM's
  `pam_systemd` registers the session; libseat then takes the display and input devices from logind,
  over the system bus dbus-broker runs. libseat is built with the logind backend only, so a compositor
  that gets no session fails to start instead of opening the devices itself.

It runs as `eqos-compositor.service`, a `Type=notify` unit: systemd considers it started once its
first frame is on the screen, so a boot that reaches `running` has a desktop. Clients find it at
`/run/user/0/wayland-0`, the runtime directory of its session.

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

## Window frames

A window whose client asks for it gets the system's frame, as the design canvas draws it (boards 02
and 03 of eQuantic Glass). A client asks through the xdg-decoration protocol, and the compositor
prefers to draw the frame; a client that never asks draws its own, as the protocol says, so a toolkit
that draws its own titlebar never gets two.

The frame is the compact titlebar:

- 32 px tall above the window's content, its top corners rounded to 12, and a 1 px edge around the
  window, white at 16 %, that follows the window's rounded bottom corners;
- the title in Inter 13/600, centred on the window and cut with an ellipsis when it does not fit;
- on the left, close, minimise and maximise: 14 px squares with r 4, 24 px apart, each with a
  24 × 24 target. They are red, amber and green on the active window, neutral on the others, where
  the title fades to half and the bar to 70 %. Their glyphs show while the pointer is over them.

What the bar does:

- dragging it moves the window, whose bar never leaves the top of the screen;
- a double-click maximises the window or restores it;
- close asks the client to close (`xdg_toplevel.close`);
- maximise asks the client to fill the screen below the bar, and a second press restores the size
  and place the window had. The window moves only when the client takes the new state on, so the
  screen never shows it half way;
- a press dims a control, which acts on release over itself; moving off before releasing cancels
  it;
- minimise is drawn as an outline and does nothing until the dock exists, since a minimised window
  needs somewhere to come back from.

The bar is a picture drawn on the CPU by `desktop/chrome` (the `eqos-chrome` crate): shapes painted
by coverage, so edges are antialiased, and the title through the same text code as the label. It is
redrawn only when what it shows changes, and the crate's tests read its pixels on the build machine.

### Corners and shadows

A framed window has one shape: its bar, its content and its edge together, with 12 px corners all
round, the compact bar's radius. The compositor draws the rest of that shape with shaders, through
what Smithay offers for drawing of one's own (`desktop/compositor/src/shape.rs`):

- **the bottom corners**: the client's surfaces are drawn through a texture shader put in place of
  Smithay's default one, which cuts them to the shape inside the edge, 11 px, so that the content,
  the edge and the outside share their corners' centres. The cut is computed in the frame's own
  pixels, so it cuts every surface of the window the same way; a window's popups are never cut;
- **the edge** below the bar is a ring between the shape and the shape inset by 1 px, so it follows
  the curve;
- **the shadow** is the design's elevation: e2, `0 40 90` black at 55 %, on the active window, and
  e1, `0 18 40` black at 35 %, on the others. It is the window's shape blurred by a Gaussian of half
  the blur radius, as CSS reads a box-shadow, and seen only outside the shape, so the translucent bar
  shows the desktop through it.

A maximised window meets the screen: square corners, no cut, no shadow. The pointer reaches a window
only on its shape or its grips (below); a corner cut away lies inside its corner's grip.

The shadow's shader takes the square-cornered rectangle's blur in closed form, a product of two error
functions, and subtracts what the corners cut away at four sampled rows in each band of corners. The
same model runs on the CPU in `eqos-chrome`, whose tests hold it to the mathematics, and the desktop
test reads the shader's pixels at the values that model gives.

### Resizing

A framed window is resized from its grips, as the design canvas's board 10 draws them:

- each side has an 8 px band, 6 px outside the frame and 2 px inside it, so a window against the
  screen's edge can still be resized; each corner has a 16 px L along both sides, which wins where
  the sides meet. A grip belongs to the window it frames, above whatever is under it, and a maximised
  window has none;
- over a grip the pointer is a double-headed arrow, ↔ or ↕ on a side and a diagonal at a corner, and
  the grip lights up as a 2 px accent-300 line along the frame, following its rounded corners;
- a drag gives the window the size the pointer does: the compositor configures the client with
  xdg-shell's `resizing` state, once per batch of input rather than on every motion, and keeps the
  sides not dragged where they were as the client commits each size. A window stays within its
  client's minimum and maximum and no smaller than 160x80, room for its bar's controls, and dragging
  its top never puts its bar under the top bar. A client that draws its own frame can start the same
  drag (`xdg_toplevel.resize`).

The compositor reports the new geometry once the drag ends (`EQUANTICOS_WINDOW_RESIZED`). Snapping to
the screen's edges, magnetic edges and snap assist come next.

## The top bar

The compositor draws the top bar of the design canvas (board 07), 28 px across the top of the screen,
above every window. It is drawn in the compositor, as GNOME Shell draws its own, rather than by a
separate client through layer-shell as KDE Plasma and COSMIC do: the bar's glass will need what only
the compositor sees, what is under it.

- **The eQuantic symbol**, 22 px in the bar's left corner, where the system menu will open. It is
  drawn from the design canvas's own SVG: `eqos-chrome` reads the path data it uses (absolute `M`,
  `L`, `C`, `Z`) and fills it by coverage, and a test keeps the copy in `desktop/chrome/assets/` equal
  to the canvas's file.
- **The active app's name**, in Inter 13/600: the `Name` of the desktop entry for the focused
  window's app_id (`/usr/share/applications/<app_id>.desktop`), or else the window's title. GNOME
  removed the app's name from its bar; eQuanticOS keeps it, as macOS does, because the app's menus will
  sit beside it.
- **The clock** on the right, `Sun 13 Dec 14:32` in the system's time zone, in Inter's tabular
  numerals so it never jitters. A `timerfd` on the wall clock, armed for the next whole minute, wakes
  the compositor as the minute turns and when the clock is set, as GNOME's wall clock does.

The bar reserves its height: new windows are centred in the area below it, maximise fills that area,
and a window's own bar cannot be dragged under it. Until the glass comes (blur and the tint that
follows what is under the bar), the bar is solid `#232838`, the design's own fallback for reduced
transparency. A click on the bar leaves the keyboard where it is.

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
   of the one before, and each asks for the compositor's frame:
   - `probe-client`, in Rust, a 640x400 window in eQuantic green (`#80b85c`) in a wl_shm buffer;
   - `probe-dmabuf`, in C, a 480x300 window in eQuantic lime (`#acf27f`) in a dumb buffer it allocates
     on the display device and hands over through linux-dmabuf, so the dma-buf path is proved in QEMU
     too;
   - `probe-gl`, in C, a 320x200 window cleared to eQuantic blue (`#1f6fd1`) with OpenGL ES through
     EGL, which waits for a click.
3. The compositor reports each window with the kind of buffer it got and `decoration=server`, and the
   test requires `buffer=shm` for the first and `buffer=dmabuf` for the second. The GL client reports
   the renderer it drew with, its EGL config (`alpha`, and `visual`, the format of the buffers the
   compositor gets) and the pixel it read back from what it drew (`drawn`): when the screen disagrees,
   that line says which side is wrong.
4. When the GL window is on screen, forge takes a screenshot and checks the desktop (`#0f2540`), the
   top bar (`#232838`) and the three windows, nested, and holds three bars to reference pictures: the
   software window's, inactive (`bar-inactive.ppm`), the GL window's, active (`bar-active.ppm`), and the
   top bar's left part, which names the GL client `GL Probe` from the desktop entry `probe-gl` ships
   (`top-bar.ppm`). Beside the software window, which is not active, it reads the desktop dimmed by
   e1's shadow, at the value `eqos-chrome`'s model of the shadow gives.
5. It drags the GL window by its bar through QEMU's virtio tablet, and when the compositor reports
   the move, finds the GL window in its new place and the window below where it was.
6. It moves the pointer onto the GL window, checks the white arrow there, and clicks. The click must
   reach the GL client, which prints where it landed in its window and exits.
7. It clicks the dma-buf window's close control. The client receives the close and exits, and the
   software window shows where the dma-buf one was.
8. It rests the pointer just out of the software window's right side: the side lights up in accent-300
   and the pointer is ↔. It drags the side 100 px out, and the window is 740x400 with its left side
   where it was, then back; then the top-left corner by (-50, -30), and the window is 690x430 at
   270,200, its right and bottom sides where they were, then back.
9. It clicks the software window's maximise control: the client redraws at 1280x740, and the screen
   is green below the top bar and the window's own, out to its square corners. At its right edge the
   pointer stays the arrow: a maximised window has no grips. A double-click on the window's bar
   restores it to 640x400 in its place.
10. Restored and alone, the window is active: the test reads its corners cut, top and bottom, the
    content inside the curve, e2's shadow beside and under it and none under the bar, all at the
    model's values, and holds its bottom-left corner, edge and shadow included, to a reference picture
    (`corner.ppm`).
11. `boot-check` reads the compositor's session back from logind (`seat=seat0 vt=1 type=wayland
    session-state=active`), checks that the session's user bus answers and that the top bar's clock
    is the system's time (`clock=system`), and reports what the clients received, `close=received`
    and `maximise=restored` (once the compositor has also shown the window restored), and the boot
    clean.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1
  screen 1/19  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/19  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,230,640x400 buffer=shm decoration=server
  screen 3/19  pointer to 0.05,0.5
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,280,480x300 buffer=dmabuf decoration=server
  screen 4/19  seen
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,330,320x200 buffer=shm decoration=server
  screen 5/19  1280x800, 9 pixels as expected (...), 642x32 at 319,198 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Tue 15 Dec 23:44"
  screen 6/19  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
  screen 7/19  322x32 at 479,298 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.3925, drag to 0.75,0.5175
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,430,320x200
  screen 8/19  1280x800, 3 pixels as expected (...), pointer to 0.65,0.65
  screen 9/19  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 10/19  1280x800, 1 pixels as expected (...), pointer to 0.327,0.33, left click
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 11/19  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.5375
  screen 12/19  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.5375, drag to 0.83125,0.5375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,230,740x400
  screen 13/19  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.5375, drag to 0.753125,0.5375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,230,640x400
  screen 14/19  pointer to 0.246875,0.24375, drag to 0.2078125,0.20625
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,200,690x430
  screen 15/19  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.20625, drag to 0.246875,0.24375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,230,640x400
  screen 16/19  pointer to 0.3023,0.2675, left click
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x740
  screen 17/19  1280x800, 4 pixels as expected (...), pointer to 0.9999,0.5
  screen 18/19  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,230,640x400
  screen 19/19  1280x800, 14 pixels as expected (...), 64x64 at 289,600 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | ...
  step 1/1  EQUANTICOS_BOOT_OK ... seat=seat0 vt=1 type=wayland session-state=active userbus=answers clock=system desktop=click-received close=received maximise=restored gl=llvmpipe
  PASS
```

The check fails loudly: asked to find black under the arrow, the same test stops at the pointer's
step with `(642,406) is #ffffff, expected #000000`; with the label drawn Bold instead of SemiBold it
stops at the label's step with `748 of 8448 pixels differ`; and with no Inter in the image it names
the screen step that never came, while the compositor reports `font=none`. Without the compositor's
wait for a drawn frame, the GL window's step stops with `(512,320) is #acf27f, expected #1f6fd1`: the
client drew its blue (`drawn=#1f6fd1ff`), and the screen kept the window under it. With the bars'
title in Inter Medium instead of SemiBold, the GL window's step stops with `636 of 20544 pixels
differ from images/desktop/golden/bar-inactive.ppm`; with the maximise control doing nothing, the
boot fails with `problems: maximise` and `maximise=none`. Its first double-click failed the same way:
libinput debounced the virtio tablet's buttons and dropped the second click whenever the compositor
read input late, until the tablet was marked virtual. Its first version, in milestone 5a, caught the
screenshot reading q35's default VGA instead of virtio-gpu; test boots with a display have no default
VGA since.

The corners and the shadows fail as loudly. With the content uncut and every shadow e1's, the last
step names the pixels: `(309,430) is #0d2139, expected #0c1d31` beside the window, and
`(320,629) is #80b85c, expected #0c1c31` in the content's corner. That step reads the screen while
`boot-check` ends the boot, and forge first reported only that QEMU's socket was gone: a screen check
now gives the first screenshot's mismatch as well as the last one's, which by then is a black screen.
A shader that does not compile stops the compositor at once (`shaders: Failed to compile Shader`), as
the first shadow did over a word GLSL reserves, `cast`.

So does resizing. Without the anchor on commit, the corner's drag leaves the window at `320,230` and
the step waiting for `geometry=270,200,690x430` never runs; with grips on a maximised window, the step
at its edge stops with `(1273,400) is #ffffff, expected #80b85c`, the ↔ pointer where the arrow
should be. That check first passed both ways: its pointer stopped 0.02 px short of where the band
would be. The first drag hung the compositor outright: the grab's end asked the pointer where it was
from inside the pointer's own grab, and waited for itself.

## The compositor's markers

In a test boot (`equanticos.test=1`) the compositor prints one line per fact the test checks; outside
tests it prints nothing:

| Line | When |
|---|---|
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id>` | its first frame is on the screen; the session is the logind session it runs in |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | with its first frame: the label, the family the font system chose (`none` without fonts) and where it is |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | a frame showing a new window is on the screen; the geometry is the content's, the bar is above it |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | a frame showing the window in a new place is on the screen, once a drag has ended |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | a frame showing the window maximised, at the size its client drew, is on the screen |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | the same, back from maximised |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | a frame showing the window at another size, in the same state, is on the screen |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | a frame without the window is on the screen |
| `EQUANTICOS_POINTER x=<x> y=<y>` | a frame showing the pointer where input moved it is on the screen |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | a frame showing the top bar with another app's name or another minute is on the screen; `app=""` when no window is active |

Each is printed at the vblank of the frame that shows it, not when the frame is drawn, so a
screenshot taken on the line shows what it says. A window is compared with what was last printed of
it, so a line always means the screen changed. The same lines go to `/run/user/0/marks`,
where `boot-check`, which cannot read the console, finds what the screen has shown.
