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
- maximise asks the client to fill the work area, between the top bar and the dock, and a second
  press restores the size and place the window had. The window moves only when the client takes the
  new state on, so the screen never shows it half way;
- minimise takes the window off the screen, to its app's tile in [the dock](#the-dock), where a
  click brings it back;
- a press dims a control, which acts on release over itself; moving off before releasing cancels
  it.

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

The compositor reports the new geometry once the drag ends (`EQUANTICOS_WINDOW_RESIZED`).

### Snapping

A window dragged by its bar snaps at the screen's edges, as board 10 draws it. The pointer decides,
not the window:

- at the top edge (in the top bar, or within 2 px below it) the window maximises;
- at the left or right edge (within 2 px) it fills that half of the work area;
- at a side within 72 px of the work area's top or bottom, it fills that quarter.

A target arms once the pointer has stayed on it 150 ms, so a fast drag past an edge never snaps by
accident. A glass outline then shows it under the dragged window: the target inset 6 px, corners of
14, accent-300 at 14 % inside a 2 px rim at 80 %. Releasing snaps the window; moving off the target
first, or releasing before it arms, does not. Snapping configures the client with the target's size
and the xdg-shell `tiled` states of the sides of the work area it touches, as Mutter tells a lone tile,
and moves the window there when the client commits that size. Halves and quarters tile the work area
exactly.

A snapped or maximised window dragged 3 px by its bar takes back the size it had before, and once its
client commits it, it goes under the pointer with the point of its bar the pointer held kept in
proportion, as GNOME, KWin and COSMIC all keep it. A snapped window resized from its grips floats at
its new size.

While no target is under the pointer, the dragged window's sides are pulled onto the lines near them,
the board's magnetic edges: each side of its frame within 8 px of a line lands on it. The lines are
the work area's sides and the sides of every other window that is not maximised and is level with it
(overlapping it, or within 40 px across), across first, then down, the nearer of a window's two sides
winning. The line a side took shows as a guide while the drag lasts: 1 px of accent-300 with a 6 px
glow, on the side's own outermost pixel, across the work area, above every window and under the top
bar and the dock. It is a pull, as KWin's and COSMIC's are, rather than GNOME's resistance, which
stops a side only on its way past an edge; and none of them draws a guide. With Alt held, a drag
neither pulls nor snaps.

### Snap assist and shared edges

Once a window dragged to a half shows there, the snap assist offers the other windows for the half
left free, as board 10 draws it. The free half dims, #0b1020 at 35 %, and a glass card in its middle
lists "Fill the other side", one pill per other window, front one first, with its app's name and the
colour of its dock tile, and "Not now". Releasing on a pill snaps that window to the free half and
brings it forward. A name is cut past 320 px, as the dock's label is, and the card offers only the
front windows that fit in the half, 14 in the work area. "Not now", Escape, a press anywhere outside
the card, a new drag or resize, or the snapped window leaving its half or closing all close it. With
no other window, or with a window already snapped to the other half or one of its quarters, no card
opens. macOS offers the free side the same way in Split View, in full screen, and Windows and
Ubuntu's Tiling Assistant do on the desktop, the latter with an app switcher; GNOME, KWin and COSMIC
offer nothing. A quarter leaves an L of three quarters free, not one rectangle, so only a half opens
the card.

A side two windows share resizes both, as the separator of macOS's Split View does. When one side of
a window is dragged and another window's opposite side meets it, within 2 px (the frames' 1 px
edges) along more than 40 px, the other side follows the dragged one, and the line stops where
either window reaches its smallest size, as Mutter's tile match and KWin's tiles keep it. It holds
for any two windows whose sides meet, not only snapped ones: the magnetic edges line windows up, and
a shared edge is what lining them up is for. Both windows float at their new sizes afterwards, as a
resized snapped window does; Split View, Mutter, KWin and Windows keep the pair together at the new
fraction.

### The window menu

Resting the pointer 400 ms on a window's maximise control, the green one, opens the window menu under
it, as macOS has offered from the same button since Sequoia and Windows 11 from its own maximise
button. Board 20 draws it: 308 px of Thick glass, its own colour at 82 %, with its shadow. In order:

- **Return to previous size**, first, once the window is snapped or maximised.
- **Move & resize**: the left, right, top and bottom halves.
- **Fill & arrange**: fill the screen, side by side, three and four. An arrangement places the window
  and the windows right behind it, in their stacking order, as macOS places its "next windows"; a
  tile is dimmed while there are not enough windows behind.
- **Move to display**, dimmed while there is one display, which the foot says.
- **Centre**: the window in the middle of the work area, at its size, or at the size it returns to.

Over a choice, every window it places is outlined where it lands, 4 px in: its own window in accent,
the others dashed and named. The foot names the choice and its keys. A click acts on release over the
same choice, and the window keeps the keyboard. A quick click on the control still maximises: a
press ends the rest. The menu stays 300 ms after the pointer leaves it and the control, and Escape,
a press outside it, or its window dragged, resized, minimised or closed closes it.

The keys do the same without the menu, on the window with the keyboard, and the window never sees
them:

| Keys | What they do |
|---|---|
| Super ← / Super → | the left / right half |
| Super Alt ↑ / Super Alt ↓ | the top / bottom half |
| Super ↑ | fill the screen |
| Super ↓ | return to the previous size |
| Super Alt 2 / 3 / 4 | side by side / three / four |
| Super C | centre |
| Super Z | open the window menu |

Super is the key Windows and GNOME users already use for the halves; macOS uses Fn or Globe with
Control, and C for centre, which eQuanticOS keeps. Full screen, Keep above other windows, moving
through the menu with the keyboard, the long press for touch, and the menu for windows that draw
their own frame come later.

## The top bar

The compositor draws the top bar of the design canvas (board 07), 28 px across the top of the screen,
above every window. It is drawn in the compositor, as GNOME Shell draws its own, rather than by a
separate client through layer-shell as KDE Plasma and COSMIC do: the bar's glass needs what only the
compositor sees, what is under it.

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

The bar reserves its height: new windows are centred in the work area below it, maximise fills that
area, and a window's own bar cannot be dragged under it. The bar is Regular glass (see
[The glass](#the-glass)). A click on the bar leaves the keyboard where it is.

## The dock

The compositor draws the dock of the design canvas (board 07) along the bottom of the screen, above
every window, for the same reason it draws the top bar: no upstream protocol lets a client both list
windows and act on them, and the glass needs what only the compositor sees.

- **The bar**: 72 px tall with corners of 24, centred 14 px above the bottom edge, Thin glass inside
  a 1 px edge of white at 18 %, as its label is. With no app open it is not drawn.
- **The tiles**: one per open app, the windows grouped by app_id, in the order the apps opened, so a
  tile never moves under a hand reaching for it. A tile is 52 px with corners of 14, 10 px from the
  dock's ends and from the next. No app ships an icon yet, so a tile shows the first letter of the
  app's name (its desktop entry's `Name`, or its window's title, as the top bar names it) on one of
  the board's tile colours, chosen by the app_id. A window that names no app gets a tile of its own,
  and an app leaves when its last window closes.
- **The running dot**: 4 px, 8 px under the tile, one per app however many windows it has.
- **The pointer**: the tile under it rises 6 px and its name shows above it in a label. A press
  compresses the tile; a release over it brings the app's front window forward with the keyboard:
  its window highest in the stack or, when every one is minimised, the one minimised last, brought
  back first. A click never minimises, as GNOME's dash does not: minimise has its own control.

A minimised window leaves the screen and keeps its place. The keyboard goes to the window then on
top, and the minimised window gets no frame callbacks until it is back, which is what xdg-shell asks a
client to throttle on. A client can minimise its own window (`xdg_toplevel.set_minimized`), and the
compositor now offers what it does, maximise and minimise, in `wm_capabilities`.

The dock reserves its room: 14 px under it, its 72 px, and 14 px above it, where a maximised window
stops (board 09). The work area is the screen less the top bar and that reserve, and it holds whether
or not the dock has tiles, so no window moves when the first app opens. Windows can still be dragged
over the dock's band, and the dock stays above them.

## The glass

The shell's controls stand on glass, as Apple puts Liquid Glass on controls and navigation and never
on content: the top bar, the dock and its label, and the snap assist's card. What is behind each one
is blurred and saturated, and the surface's picture goes over it with its fill, its 1 px edge where
it has one, and its rim, a 1 px highlight along the top inside the edge and a shade along the
bottom. Apple gives no numbers for its materials, so the design system's are taken (Foundations,
"Glass materials"):

| Material | Where | Blur | Saturation | Fill | Rim |
|---|---|---|---|---|---|
| Thin | the dock and its label | 20 | 160 % | white 8 % | white 28 % on top |
| Regular | the top bar | 28 | 180 % | white 12 % | white 32 % on top, ink 18 % below |

The snap assist's card keeps board 10's own drawing: Regular's blur, saturation and rim under the
card's colour at 85 %.

How it is drawn:

- **The backdrop, drawn again offscreen.** Smithay 0.7 gives an element no way to read what was
  drawn behind it, and a copy of the frame would read pixels the damage tracker did not repaint, the
  glass's own among them. So before each frame, the elements behind a surface are drawn into a
  texture of its region (the surface and three deviations of its blur around it) by a damage tracker
  of its own.
- **Blurred only when something changed.** That tracker says when anything behind the surface
  changed; only then is the backdrop blurred again and the surface's glass redrawn.
- **A Gaussian, as CSS's `blur()` is.** The backdrop is halved three times, each halving a 2x2
  average, blurred at an eighth of its size by a Gaussian in two passes, and drawn back at full
  size. The Gaussian adds only the variance the halvings and the drawing back do not, as GNOME's
  `ClutterBlur` reduces before it blurs. KWin, Hyprland and COSMIC use dual Kawase instead.
- **Saturated, then cut.** The drawing back saturates as CSS's `saturate()` does and cuts to the
  surface's rounded shape; the fill and the rim are in the surface's picture, drawn by
  `eqos-chrome`.

Where the glass's shaders do not compile, the surfaces are the design's solid fallback, `#232838`,
with the same edge and rim, and `EQUANTICOS_COMPOSITOR_READY` ends with `glass=solid` in place of
`glass=blur`.

### Adaptive tint

The bars' tint follows what is behind them, as Apple adapts the glass of small elements such as
toolbars: their text and symbols turn darker over light content and lighter over dark content.
For the top bar, the dock and its label:

- **The reading.** Once a bar's backdrop changed, and at most four times a second (board 07's 4 Hz),
  the compositor reads back the blurred backdrop under it from the GPU, an eighth of its size, and
  measures it as the glass shows it, saturated: its mean relative luminance, and its darkest and
  lightest pixels.
- **The ink.** Light (`#EEF1F8`) or dark (`#0E1324`): dark where the mean luminance is past 0.178,
  where both inks contrast alike with what is behind them, with a hysteresis of 0.1 around it so
  that the ink never flickers.
- **Just enough tint.** The fill is the least that keeps the ink at 4.5 : 1 on the worst pixel:
  under dark ink, white from board 07's light bars (45 % on the top bar, 40 % on the dock) up; under
  light ink, the material's own white, or ink-950 where what is behind is too bright for white.
- **What follows the ink.** The top bar's text and its eQuantic symbol, in colour under dark ink
  (the canvas's version of the mark for light backgrounds), the dock's running dots, the label's
  text, and, under dark ink, board 07's light bar's edge (white at 70 %) and shade (ink at 6 %).

The snap assist's card keeps light ink: its own colour at 85 % keeps it at 8.7 : 1 even over white.
The light that follows the pointer, edge refraction and the Reduce transparency setting come later.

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
     too. It draws a new buffer at each size the compositor asks for
     (`EQUANTICOS_DMABUF_RESIZED size=<w>x<h>`);
   - `probe-gl`, in C, a 320x200 window cleared to eQuantic blue (`#1f6fd1`) with OpenGL ES through
     EGL, which waits for a click.
3. The compositor reports each window with the kind of buffer it got and `decoration=server`, and the
   test requires `buffer=shm` for the first and `buffer=dmabuf` for the second. The GL client reports
   the renderer it drew with, its EGL config (`alpha`, and `visual`, the format of the buffers the
   compositor gets) and the pixel it read back from what it drew (`drawn`): when the screen disagrees,
   that line says which side is wrong.
4. When the GL window is on screen, forge takes a screenshot and checks the desktop (`#0f2540`), the
   top bar's glass over it (`#1f416c`: the desktop's blue saturated to 180 % under white at 12 %)
   and the three windows, nested, and holds three bars to reference pictures: the software window's,
   inactive (`bar-inactive.ppm`), the GL window's, active (`bar-active.ppm`), and the top bar's left
   part, which names the GL client `GL Probe` from the desktop entry `probe-gl` ships
   (`top-bar.ppm`). Beside the software window, which is not active, it reads the desktop dimmed by
   e1's shadow, at the value `eqos-chrome`'s model of the shadow gives.
5. The dock holds the three apps, `Software Probe, DMA-BUF Probe, GL Probe`, named by the desktop
   entries the probes ship. The test holds it to a reference picture (`dock.ppm`), reads its glass
   over the desktop (`#183860`) and the running dot under each tile. It rests the pointer on the
   middle tile, which rises with its label (`dock-hover.ppm`), and clicks: the dma-buf window comes
   in front of the GL one and the top bar names it. A click on the GL app's tile brings the GL
   window back.
6. It drags the GL window by its bar through QEMU's virtio tablet, and when the compositor reports
   the move, finds the GL window in its new place and the window below where it was.
7. It moves the pointer onto the GL window, checks the white arrow there, and clicks. The click must
   reach the GL client, which prints where it landed in its window and exits.
8. It drags the dma-buf window to the left edge, reads the preview and releases: the window fills the
   left half, the right half dims, and the snap assist's card offers `Software Probe`, held to a
   reference picture (`snap-assist.ppm`). Escape closes the card. Snapped again, the window opens it
   again, and a click on the pill fills the right half with the software window. Dragged out and back
   to the right edge, the software window snaps there again with no card, since the left half is
   filled. The test drags the software window's left side, which the dma-buf window's right side
   meets at x=640, 100 px right: the dma-buf window grows to 740 wide with it, read past x=640 under
   the software window's shadow. Then the side goes back.
9. It clicks the dma-buf window's close control. The client receives the close and exits. The
   software window is brought back to 640x400 at `320,180` by its bottom side and its bar.
10. It rests the pointer just out of the software window's right side: the side lights up in accent-300
    and the pointer is ↔. It drags the side 100 px out, and the window is 740x400 with its left side
    where it was, then back; then the top-left corner by (-50, -30), and the window is 690x430 at
    270,150, its right and bottom sides where they were, then back.
11. It drags the software window by its bar to the left edge and holds the button down there: after
    150 ms the left half's preview shows, and the test reads its rim, its fill and the other half
    plain. Released, the window fills the left half at `0,60,640x640`. Dragged out of the half to the
    right edge near the top, held, the top-right quarter's preview shows; released, the window fills
    the quarter at `640,60,640x304`. Dragged out from the middle of its bar to (640, 164), it comes
    back at its own size with the middle of its bar under the pointer, at `320,180`, where it was.
12. It drags the window to 5 px from the work area's left side and holds it: its side is pulled onto
    the work area's, and the guide shows down the side, read below the window and below the top bar.
    Released, the window is at `1,180`, against the side. Alt goes down, and once the compositor
    reports it (`EQUANTICOS_MODIFIERS alt=down`), the window is dragged 4 px back to the right: it
    stays at `5,180`, where the pointer left it. Alt comes up, and the window is dragged back to
    `320,180`. Then it is dragged 500 px down, its green under the dock: the dock reads it and turns
    to dark ink on white at 40 % (`EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40`), held
    to a reference picture (`dock-tint.ppm`), and the window goes back up.
13. It rests the pointer on the software window's maximise control: the window menu opens under it,
    held to a reference picture (`window-menu.ppm`). Over the left half's tile, the left half of the
    work area is outlined in accent, read on both its sides, and a click snaps the window there.
    Resting on the snapped window's control opens the menu with Return to previous size first, and a
    click on it brings the window back to `320,180`. Then Super goes down, and once the compositor
    reports it (`logo=down`), ← snaps the window left and ↓ returns it.
14. It clicks the software window's minimise control: the desktop is plain where the window was, and
    the dock keeps its app's tile, the only one (`dock-minimised.ppm`). A click on the tile brings the
    window back where it was.
15. It clicks the window's maximise control: the client redraws at 1280x640, and the screen is green
    from below the top bar and the window's own bar down to 14 px above the dock, out to its square
    corners, with its edge under it. The dock's glass blurs the window's green into its top, held to
    a reference picture (`dock-glass.ppm`). At its right edge the pointer stays the arrow: a
    maximised window has no grips. A double-click on the window's bar restores it to 640x400 in its
    place.
16. Restored and alone, the window is active: the test reads its corners cut, top and bottom, the
    content inside the curve, e2's shadow beside and under it and none under the bar, all at the
    model's values, and holds its bottom-left corner, edge and shadow included, to a reference picture
    (`corner.ppm`).
17. `boot-check` reads the compositor's session back from logind (`seat=seat0 vt=1 type=wayland
    session-state=active`), checks that the session's user bus answers and that the top bar's clock
    is the system's time (`clock=system`), and reports what the clients received, `close=received`
    and `maximise=restored` (once the compositor has also shown the window restored), and the boot
    clean.

```bash
./eqos test desktop
```

```
          | EQUANTICOS_COMPOSITOR_READY output=Virtual-1 mode=1280x800@75 socket=wayland-0 renderer=gles:llvmpipe session=1 glass=blur
  screen 1/58  seen
          | EQUANTICOS_TEXT label="eQuanticOS" font=Inter box=24,751,116x25
  screen 2/58  176x48 at 16,740 as images/desktop/golden/label.ppm
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps=""
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client geometry=320,180,640x400 buffer=shm decoration=server
  screen 3/58  pointer to 0.05,0.5
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-dmabuf geometry=400,230,480x300 buffer=dmabuf decoration=server
  screen 4/58  seen
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-gl geometry=480,280,320x200 buffer=shm decoration=server
  screen 5/58  1280x800, 9 pixels as expected (...), 642x32 at 319,148 as images/desktop/golden/bar-inactive.ppm
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 6/58  1280x800, 1 pixels as expected (...), 240x28 at 0,0 as images/desktop/golden/top-bar.ppm, pointer to 0.05,0.55
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe, GL Probe"
  screen 7/58  1280x800, 4 pixels as expected (...), 196x72 at 542,714 as images/desktop/golden/dock.ppm, pointer to 0.5,0.98
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
  screen 8/58  196x110 at 542,672 as images/desktop/golden/dock-hover.ppm, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
  screen 9/58  1280x800, 1 pixels as expected (...), pointer to 0.5484375,0.9375, left click
          | EQUANTICOS_TOPBAR app="GL Probe" clock="Sun 20 Dec 20:33"
  screen 10/58  1280x800, 1 pixels as expected (...), pointer to 0.05,0.5
  screen 11/58  322x32 at 479,248 as images/desktop/golden/bar-active.ppm, pointer to 0.6,0.33, drag to 0.75,0.455
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-gl geometry=672,380,320x200
  screen 12/58  1280x800, 3 pixels as expected (...), pointer to 0.65,0.5875
  screen 13/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_GL_SHOWN renderer=llvmpipe (LLVM 23.1.7, 256 bits) linux-dmabuf=yes alpha=0 visual=XR24 drawn=#1f6fd1ff
          | EQUANTICOS_GL_CLICK button=272 x=160 y=90
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-gl
  screen 14/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.2675, drag to 0,0.4, held
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:33"
          | EQUANTICOS_DOCK apps="Software Probe, DMA-BUF Probe"
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 15/58  1280x800, 1 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
  screen 16/58  1280x800, 2 pixels as expected (...)
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 17/58  1280x800, 1 pixels as expected (...), 200x150 at 860,290 as images/desktop/golden/snap-assist.ppm, esc down
          | EQUANTICOS_SNAP_ASSIST closed
  screen 18/58  1280x800, 1 pixels as expected (...), pointer to 0.25,0.055, esc up, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 19/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=-240,336,480x300
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-dmabuf target=left geometry=0,60,640x640
          | EQUANTICOS_SNAP_ASSIST side=right apps="Software Probe"
  screen 20/58  pointer to 0.7265625,0.44625, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_SNAP_ASSIST closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 21/58  1280x800, 3 pixels as expected (...), pointer to 0.75,0.055, drag to 0.9999,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=right geometry=640,28,640x672
  screen 22/58  release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=right geometry=640,60,640x640
  screen 23/58  1280x800, 2 pixels as expected (...), pointer to 0.49921875,0.5, drag to 0.57734375,0.5
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=640,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,740x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=740,60,540x640
  screen 24/58  1280x800, 3 pixels as expected (...), pointer to 0.57734375,0.5, drag to 0.49921875,0.5
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-dmabuf geometry=0,60,640x640
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x640
  screen 25/58  1280x800, 2 pixels as expected (...), pointer to 0.01484375,0.055, left click
          | EQUANTICOS_TOPBAR app="DMA-BUF Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_UNMAPPED app_id=eqos-probe-dmabuf
  screen 26/58  pointer to 0.78125,0.8775, drag to 0.78125,0.5775
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_DOCK apps="Software Probe"
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=640,60,640x400
  screen 27/58  pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 28/58  1280x800, 2 pixels as expected (...), pointer to 0.753125,0.475
  screen 29/58  1280x800, 3 pixels as expected (...), pointer to 0.753125,0.475, drag to 0.83125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,740x400
  screen 30/58  1280x800, 2 pixels as expected (...), pointer to 0.83125,0.475, drag to 0.753125,0.475
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 31/58  pointer to 0.246875,0.18125, drag to 0.2078125,0.14375
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=270,150,690x430
  screen 32/58  1280x800, 2 pixels as expected (...), pointer to 0.2078125,0.14375, drag to 0.246875,0.18125
          | EQUANTICOS_WINDOW_RESIZED app_id=eqos-probe-client geometry=320,180,640x400
  screen 33/58  pointer to 0.5,0.205, drag to 0,0.4, held
          | EQUANTICOS_SNAP_PREVIEW target=left geometry=0,28,640x672
  screen 34/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=-320,336,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 35/58  1280x800, 3 pixels as expected (...), pointer to 0.25,0.055, drag to 0.9999,0.075, held
          | EQUANTICOS_SNAP_PREVIEW target=top-right geometry=640,28,640x336
  screen 36/58  1280x800, 3 pixels as expected (...), release
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=959,76,640x400
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=top-right geometry=640,60,640x304
  screen 37/58  1280x800, 2 pixels as expected (...), pointer to 0.75,0.055, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 38/58  1280x800, 2 pixels as expected (...), pointer to 0.5,0.205, drag to 0.25390625,0.205, held
          | EQUANTICOS_GUIDES x=0 y=none
  screen 39/58  1280x800, 2 pixels as expected (...), release
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=1,180,640x400
  screen 40/58  1280x800, 1 pixels as expected (...), alt down
          | EQUANTICOS_MODIFIERS alt=down ctrl=up shift=up logo=up
  screen 41/58  pointer to 0.25078125,0.205, drag to 0.25390625,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=5,180,640x400
  screen 42/58  pointer to 0.25390625,0.205, alt up, drag to 0.5,0.205
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 43/58  pointer to 0.5,0.205, drag to 0.5,0.83
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,680,640x400
          | EQUANTICOS_GLASS surface=dock ink=dark fill=#ffffff@0.40
  screen 44/58  72x72 at 604,714 as images/desktop/golden/dock-tint.ppm, pointer to 0.5,0.83, drag to 0.5,0.205
          | EQUANTICOS_WINDOW_MOVED app_id=eqos-probe-client geometry=320,180,640x400
  screen 45/58  pointer to 0.3023,0.205
          | EQUANTICOS_GLASS surface=dock ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 46/58  308x260 at 354,177 as images/desktop/golden/window-menu.ppm, pointer to 0.3109375,0.28875
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=left
  screen 47/58  1280x800, 2 pixels as expected (...), left click
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 48/58  pointer to 0.05234375,0.055
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client shown
  screen 49/58  pointer to 0.146875,0.1, left click
          | EQUANTICOS_WINDOW_MENU app_id=eqos-probe-client hover=restore
          | EQUANTICOS_WINDOW_MENU closed
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 50/58  meta_l down
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=down
  screen 51/58  left down
          | EQUANTICOS_WINDOW_SNAPPED app_id=eqos-probe-client target=left geometry=0,60,640x640
  screen 52/58  left up, down down
          | EQUANTICOS_WINDOW_UNSNAPPED app_id=eqos-probe-client geometry=320,180,640x400
  screen 53/58  pointer to 0.28359375,0.205, down up, meta_l up, left click
          | EQUANTICOS_MODIFIERS alt=up ctrl=up shift=up logo=up
          | EQUANTICOS_WINDOW_MINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 54/58  1280x800, 2 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-minimised.ppm, pointer to 0.5,0.9375, left click
          | EQUANTICOS_TOPBAR app="" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_GLASS surface=dock-label ink=light fill=#ffffff@0.08
          | EQUANTICOS_WINDOW_UNMINIMISED app_id=eqos-probe-client geometry=320,180,640x400
  screen 55/58  1280x800, 2 pixels as expected (...), pointer to 0.3023,0.205, left click
          | EQUANTICOS_TOPBAR app="Software Probe" clock="Sun 20 Dec 20:34"
          | EQUANTICOS_WINDOW_MAXIMISED app_id=eqos-probe-client geometry=0,60,1280x640
  screen 56/58  1280x800, 6 pixels as expected (...), 72x72 at 604,714 as images/desktop/golden/dock-glass.ppm, pointer to 0.9999,0.5
  screen 57/58  1280x800, 1 pixels as expected (...), pointer to 0.5,0.055, left double-click
          | EQUANTICOS_WINDOW_RESTORED app_id=eqos-probe-client geometry=320,180,640x400
  screen 58/58  1280x800, 14 pixels as expected (...), 64x64 at 289,550 as images/desktop/golden/corner.ppm
          | EQUANTICOS_DMABUF_SHOWN size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=480x300
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_RESIZED size=740x640
          | EQUANTICOS_DMABUF_RESIZED size=640x640
          | EQUANTICOS_DMABUF_CLOSED
          | EQUANTICOS_CLIENT_SHOWN size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=540x640
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=740x400
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=690x430
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x304
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=640x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
          | EQUANTICOS_CLIENT_RESIZED size=1280x640
          | EQUANTICOS_CLIENT_RESIZED size=640x400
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
step names the pixels: `(309,380) is #0d2139, expected #0c1d31` beside the window, and
`(320,579) is #80b85c, expected #0c1c31` in the content's corner. That step reads the screen while
`boot-check` ends the boot, and forge first reported only that QEMU's socket was gone: a screen check
now gives the first screenshot's mismatch as well as the last one's, which by then is a black screen.
A shader that does not compile stops the compositor at once (`shaders: Failed to compile Shader`), as
the first shadow did over a word GLSL reserves, `cast`.

So does resizing. Without the anchor on commit, the corner's drag leaves the window at `320,180` and
the step waiting for `geometry=270,150,690x430` never runs; with grips on a maximised window, the step
at its edge stops with `(1273,400) is #ffffff, expected #80b85c`, the ↔ pointer where the arrow
should be. That check first passed both ways: its pointer stopped 0.02 px short of where the band
would be. The first drag hung the compositor outright: the grab's end asked the pointer where it was
from inside the pointer's own grab, and waited for itself.

So does snapping. With the preview inset 8 px instead of 6, the step holding the drag at the left
edge stops with `(320,34) is #0f2540, expected #558fc8`, where the preview's rim should be. Its first
run stalled after the quarter: the window was reported unsnapped while it still showed at the
quarter's size, so the step waiting for it back at `320,180,640x400` never ran.

So do the magnetic edges. With the pull at 3 px instead of 8, no guide shows and the test stops after
the drag to 5 px from the side. The first runs of the Alt step stopped too: the compositor saw Alt
pressed and released after the whole drag, though forge sent it first. The keyboard and the tablet
are two devices, and a compositor that reads input late takes each one's queued events in turn. A
600 ms lead held for a while and raced again when the test grew, so the test now waits for the
compositor's own report that Alt is down before it drags.

So do snap assist and the shared edge. With the pairing turned off, the step after the shared edge's
drag stops with `(700,400) is #0d2139, expected #99d771`: the desktop, where the dma-buf window should
have grown. With the card opening over a filled half, the step that snaps the software window again
stops with `(320,400) is #29353c, expected #acf27f`: the card, over the dma-buf window. The first run
stalled after the drag: each window is reported unsnapped, at its half, before it is reported resized,
and the step waited for the wrong line. A later one stopped with the dma-buf window 650 wide: a size
asked for while the probe was drawing the one before waited for the next event to be drawn.

So does the glass. With its blur turned down to a deviation of 0.3, the step holding the dock and
its label stops with `711 of 21560 pixels differ from images/desktop/golden/dock-hover.ppm`: the
label shows the tiles under it sharp.

So does its tint. With the ink held light, the dock never turns dark over the window: it keeps light
ink and darkens its glass with ink-950 instead (`fill=#0b1020@0.40`), and the test stops there. Its
first runs found two defects. A framed window's rounded cut was read where a pixel is in the frame,
so in the glass's backdrop, drawn offscreen at its region's origin, the window under the dock was
cut away: the cut now moves with where the window is drawn. And the shared edge's step stalled with
the window at its old side: the press's configure, which takes a snapped window's tiled states
away, was acked after the release, and the compositor let go of the resize's anchor then; it now
keeps it until the client has acked every configure.

So does the dock. With the running dot drawn 1 px higher, the dock's step stops with `48 of 14112
pixels differ from images/desktop/golden/dock.ppm (the first at 576,779: #606572 where the reference
has #232838)`. Its first run stopped at the maximised window with `(0,700) is #36485f, expected
#0f2540`: the window's 1 px edge, which the screen's bottom used to hide, now shows above the dock's
reserve, and the step reads it there.

So does the window menu. With the outlines drawn 8 px in instead of 4, the step over the left half's
tile stops with `(5,500) is #0f2540, expected #66a9ea; (634,650) is #0d2037, expected #66a9ea`: the
desktop and the window, where the outline's sides should be. Its first runs read the outline's right
side under the menu itself, then under the menu's shadow, a shade darker: the check reads it 150 px
lower down.

## The compositor's markers

In a test boot (`equanticos.test=1`) the compositor prints one line per fact the test checks; outside
tests it prints nothing:

| Line | When |
|---|---|
| `EQUANTICOS_GLASS surface=<top-bar\|dock\|dock-label> ink=<light\|dark> fill=<#rrggbb>@<alpha>` | a frame showing the bar with another tint is on the screen |
| `EQUANTICOS_COMPOSITOR_READY output=<connector> mode=<w>x<h>@<Hz> socket=wayland-0 renderer=gles:<GL renderer> session=<id> glass=<blur\|solid>` | its first frame is on the screen; the session is the logind session it runs in, and `glass` says whether the shell's surfaces stand on glass or on the solid fallback |
| `EQUANTICOS_TEXT label="<text>" font=<family> box=<x>,<y>,<w>x<h>` | with its first frame: the label, the family the font system chose (`none` without fonts) and where it is |
| `EQUANTICOS_WINDOW_MAPPED app_id=<id> geometry=<x>,<y>,<w>x<h> buffer=<shm\|dmabuf> decoration=<server\|client>` | a frame showing a new window is on the screen; the geometry is the content's, the bar is above it |
| `EQUANTICOS_WINDOW_MOVED app_id=<id> geometry=...` | a frame showing the window in a new place is on the screen, once a drag has ended |
| `EQUANTICOS_WINDOW_MAXIMISED app_id=<id> geometry=...` | a frame showing the window maximised, at the size its client drew, is on the screen |
| `EQUANTICOS_WINDOW_RESTORED app_id=<id> geometry=...` | the same, back from maximised |
| `EQUANTICOS_WINDOW_RESIZED app_id=<id> geometry=...` | a frame showing the window at another size, in the same state, is on the screen |
| `EQUANTICOS_WINDOW_SNAPPED app_id=<id> target=<target> geometry=...` | a frame showing the window snapped to a half or a quarter (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`), or to another one, is on the screen |
| `EQUANTICOS_WINDOW_UNSNAPPED app_id=<id> geometry=...` | a frame showing the window floating again is on the screen |
| `EQUANTICOS_GUIDES x=<x\|none> y=<y\|none>` | a frame showing the guides of a dragged window's pulled sides is on the screen; each is the column or row the guide is drawn on |
| `EQUANTICOS_SNAP_PREVIEW target=<target> geometry=<x>,<y>,<w>x<h>` | a frame showing a snap target's preview is on the screen; the geometry is the target's, the framed window's with its bar |
| `EQUANTICOS_SNAP_ASSIST side=<left\|right> apps="<name>, <name>, ..."` | a frame showing the snap assist's card for that half, offering those windows, is on the screen |
| `EQUANTICOS_SNAP_ASSIST closed` | a frame without the card is on the screen |
| `EQUANTICOS_WINDOW_MENU app_id=<id> shown` | a frame showing the window menu on that window is on the screen |
| `EQUANTICOS_WINDOW_MENU app_id=<id> hover=<choice>` | a frame showing that choice lit is on the screen: `restore`, `left`, `right`, `top`, `bottom`, `fill`, `two`, `three`, `four`, `display` or `centre` |
| `EQUANTICOS_WINDOW_MENU closed` | a frame without the menu is on the screen |
| `EQUANTICOS_MODIFIERS alt=<down\|up> ctrl=<down\|up> shift=<down\|up> logo=<down\|up>` | the keyboard's modifiers changed; it is printed when the compositor reads the key, not at a vblank |
| `EQUANTICOS_WINDOW_MINIMISED app_id=<id> geometry=...` | a frame without the minimised window is on the screen; the geometry is where it was, and comes back to |
| `EQUANTICOS_WINDOW_UNMINIMISED app_id=<id> geometry=...` | a frame showing the window back from the dock is on the screen |
| `EQUANTICOS_WINDOW_UNMAPPED app_id=<id>` | a frame without the window is on the screen |
| `EQUANTICOS_POINTER x=<x> y=<y>` | a frame showing the pointer where input moved it is on the screen |
| `EQUANTICOS_TOPBAR app="<name>" clock="<text>"` | a frame showing the top bar with another app's name or another minute is on the screen; `app=""` when no window is active |
| `EQUANTICOS_DOCK apps="<name>, <name>, ..."` | a frame showing the dock with other apps is on the screen; `apps=""` when no app is open |

Each is printed at the vblank of the frame that shows it, not when the frame is drawn, so a
screenshot taken on the line shows what it says. A window is compared with what was last printed of
it, so a line always means the screen changed. The same lines go to `/run/user/0/marks`,
where `boot-check`, which cannot read the console, finds what the screen has shown.
