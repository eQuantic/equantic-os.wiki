# Changelog

> 🌐 This page in: **English** · [Português](Changelog-pt-BR) · [Español](Changelog-es) · [Français](Changelog-fr) · [Deutsch](Changelog-de)

Every milestone of eQuanticOS, newest first: what it brought, and where to read the rest. There are
no numbered releases yet; each milestone is a commit on `main`, and its test is what proves it. What
comes next is in the [Roadmap](Roadmap).

## Milestone 8l: the window menu

*December 20, 2026* · [`f177ae4`](https://github.com/eQuantic/equantic-os/commit/f177ae4)

Resting the pointer on a window's maximise control opens the window menu, as macOS does from the
same button and as board 20 draws it: on Thick glass, Return to previous size once the window is
placed, the four halves, then fill, side by side, three and four, which place the windows right
behind it in their stacking order, then Move to display and Centre. Over a choice, every window it
places is outlined where it lands, and the foot names its keys: Super with the arrows, Alt for the
top and bottom halves, Alt and a digit for the arrangements, C to centre and Z for the menu, which
work without it too. A click on the control still maximises. The desktop test opens the menu, holds
it to a reference picture, snaps the window left from it and returns it, then does the same with
Super ← and Super ↓. See [Graphics](Graphics#the-window-menu).

## Milestone 8k: the glass's adaptive tint

*December 20, 2026* · [`6dc5ecc`](https://github.com/eQuantic/equantic-os/commit/6dc5ecc)

The bars' tint follows what is behind them, as Apple adapts the glass of toolbars and as board 07
draws it: at most four times a second, the compositor reads back the blurred backdrop under the top
bar, the dock and its label, and their ink turns dark over light content and light over dark, with a
hysteresis of 0.1 so that it never flickers. The fill under it is the least that keeps the ink at
4.5 : 1 on the worst pixel, and the top bar's symbol turns to colour under dark ink. The desktop
test drags a window under the dock and reads it turn dark. On the way, two defects were fixed: the
glass's backdrop cut framed windows in the wrong place, and a resize could forget its anchor when
the client acked a configure late. See [Graphics](Graphics#adaptive-tint).

## Milestone 8j: the glass

*December 20, 2026* · [`819dd8f`](https://github.com/eQuantic/equantic-os/commit/819dd8f)

The shell's controls stand on glass: the top bar, the dock and its label, and the snap assist's card
blur and saturate what is behind them, under their fill and a 1 px rim, in the design system's
materials, Thin for the dock and Regular for the top bar. Smithay 0.7 lets no element read what is
behind it, so each backdrop is drawn again offscreen by a damage tracker of its own, and blurred
again only when something behind it changed: halved three times and blurred by a Gaussian at an
eighth of its size. Where the blur's shaders do not compile, the surfaces stay the design's solid
fallback. The desktop test reads the top bar's glass over the desktop at its model's colour, and the
dock blurring a maximised window's edge. See [Graphics](Graphics#the-glass).

## Milestone 8i: snap assist and shared edges

*December 20, 2026* · [`c572e26`](https://github.com/eQuantic/equantic-os/commit/c572e26)

After a window is snapped to a half, the snap assist dims the half left free and offers the other
windows on a glass card, as the design canvas's board 10 draws it: a click on one fills that half
with it, and "Not now", Escape or a press outside closes the card. A side two windows share resizes
both, the line stopping where either reaches its smallest size. The dma-buf probe draws at each size
the compositor asks for, so the desktop test puts two windows side by side from the card and drags
their shared edge. Test steps now put keys down and let them go in separate steps (`keys_down`,
`keys_up`), and the compositor reports the keyboard's modifiers, so the test waits for Alt to be seen
before it drags. See [Graphics](Graphics#snap-assist-and-shared-edges).

## Milestone 8h: magnetic edges, and Alt to drag freely

*December 19, 2026* · [`4e09aa3`](https://github.com/eQuantic/equantic-os/commit/4e09aa3)

While no snap target is under the pointer, a dragged window's sides are pulled onto the lines near
them, as the design canvas's board 10 draws it: within 8 px of the work area's sides or of the sides
of a window level with it, the nearer side winning. The line a side took shows as a guide, 1 px of
accent-300 with a glow, above every window. With Alt held, a drag neither pulls nor snaps. A test
step can hold keys through its drag (`keys`), ahead of it by 600 ms so that a compositor reading
input late still sees them first, and the desktop test pulls a window against the left side, reads
its guide, and drags it off with Alt held. See [Graphics](Graphics#snapping).

## Milestone 8g: snapping to the screen's edges

*December 19, 2026* · [`7562d48`](https://github.com/eQuantic/equantic-os/commit/7562d48)

A window dragged by its bar snaps at the screen's edges, as the design canvas's board 10 draws it:
the top edge maximises it, a side fills that half of the work area, and a side within 72 px of the
work area's top or bottom that quarter. The pointer decides, and a target arms after 150 ms, when a
glass outline shows it under the window. The client gets the target's size and the `tiled` states of
the sides it touches. Dragged 3 px, a snapped or maximised window comes back out at its own size under
the pointer. A test step can now hold a drag (`hold`, `release`), and the desktop test reads both
previews, snaps the window to the left half and the top-right quarter, and drags it back out. See
[Graphics](Graphics#snapping).

## Milestone 8f: the dock

*December 16, 2026* · [`ea9e729`](https://github.com/eQuantic/equantic-os/commit/ea9e729)

The compositor draws the dock of the design canvas's board 07 along the bottom of the screen, above
every window: one tile per open app, grouped by app_id in the order the apps opened, with the first
letter of the app's name until apps ship icons, and a running dot. The tile under the pointer rises
with its name above it, and a click brings the app's front window forward, minimised or not. The
titlebar's minimise control works: a minimised window leaves the screen and its tile brings it back,
and the keyboard goes to the window then on top. The work area ends 14 px above the dock, as board 09
draws a maximised window. The desktop test reads the dock, switches between two apps from it, and
minimises a window and brings it back. See [Graphics](Graphics#the-dock).

## Milestone 8e: resizing from the edges

*December 16, 2026* · [`e03da10`](https://github.com/eQuantic/equantic-os/commit/e03da10)

A framed window is resized from its grips, as the design canvas's board 10 draws them: an 8 px band
on each side, 6 px outside the frame and 2 px in, and a 16 px L at each corner, which wins where the
sides meet and holds the corner cut away. The grip under the pointer lights up in accent-300 along the
frame, and the pointer becomes the double-headed arrow of its way. A drag configures the client with
xdg-shell's `resizing` state once per batch of input, within its limits and a 160x80 floor, and keeps
the sides not dragged in place as the client commits each size; a client drawing its own frame can
start the same drag. The desktop test lights a side, drags it out and back, drags a corner out and
back, and finds no grips on a maximised window. See [Graphics](Graphics#resizing).

## Milestone 8d: corners and shadows

*December 15, 2026* · [`bda602c`](https://github.com/eQuantic/equantic-os/commit/bda602c)

A framed window has 12 px corners all round, the compact bar's radius: the compositor cuts the
client's surfaces to the curve with a texture shader in place of Smithay's default one, working in
the frame's own pixels, and draws the edge as a ring that follows it. Each window casts the design's
shadow, e2 when it is active and e1 when it is not, seen only outside its shape; a maximised window
has square corners and none. The pointer reaches a window only on its shape. The shadow's shader is
exact along the edges and samples only what the corners cut away, and eqos-chrome runs the same model
on the CPU, held to the mathematics by its tests; the desktop test reads the corners and the shadow on
the screen at that model's values, and a click in a cut corner must reach the desktop. See
[Graphics](Graphics#corners-and-shadows).

## Milestone 8c: the top bar

*December 15, 2026* · [`9b7a950`](https://github.com/eQuantic/equantic-os/commit/9b7a950)

The compositor draws the top bar of the eQuantic Glass design across the top of the screen: the
eQuantic symbol, the active app's name, taken from its desktop entry or else the window's title, and
the clock in the system's time zone, woken as each minute turns and when the clock is set. Windows are
placed, maximised and dragged in the area below it. The bar is drawn in the compositor, as GNOME Shell
draws its own, and solid until the glass comes. eqos-chrome learned to fill vector paths, and draws
the symbol from the design canvas's own SVG. The desktop test holds the bar's left part to a reference
picture and requires the clock to be the system's time. This is the first design that opened with a
Prior art section, as the project now asks. See [Graphics](Graphics#the-top-bar).

## Milestone 8b: sessions through logind

*December 15, 2026* · [`b934e04`](https://github.com/eQuantic/equantic-os/commit/b934e04)

Every image with systemd has a D-Bus system bus, run by dbus-broker, and logind on it; the boot report
names both, and a boot without them fails. The compositor runs in a logind session of type `wayland`
on seat0 and VT 1: its unit opens the session through a PAM service of its own, Linux-PAM's
`pam_systemd` registers it, and libseat, now built with the logind backend only, takes the display and
input devices from logind. The desktop test reads the session back from logind and requires the
session's user bus to answer. Linux-PAM is built without `pam_unix`, since nobody logs in with a
password yet, and its build needs libcrypt, which libxcrypt provides now that glibc no longer ships it;
expat comes with the bus. The disk image's boots are blessed by systemd's own health check,
`systemd-boot-check-no-failures`, which needed the bus, in place of the script that stood in for it.
See [Graphics](Graphics#the-compositor) and [Updates](Updates#boot-counting).

## Milestone 8a: window frames

*December 14, 2026* · [`cfd2bb3`](https://github.com/eQuantic/equantic-os/commit/cfd2bb3)

Windows get the system's frame: the compact titlebar of the eQuantic Glass design, drawn by the
compositor for every client that asks through xdg-decoration. The title is in Inter, centred on the
window, and close, minimise and maximise sit on the left, coloured on the active window and neutral on
the others. Dragging the bar moves the window, close asks the client to close, and maximise or a
double-click fills the screen and restores the window; minimise waits for the dock. The frame is
drawn by a new crate, `eqos-chrome`, whose tests run on the build machine. The desktop test holds an
active and an inactive bar to reference pictures, drags, closes, maximises and restores windows, and
requires each client to say what it received; forge's screen steps learned to drag and double-click.
The first double-click found that libinput debounced the buttons of QEMU's virtual tablet and lost the
second click whenever the compositor read input late; the tablet is now marked virtual, as spice's
is. See [Graphics](Graphics#window-frames).

## Milestone 7b: llvmpipe

*December 14, 2026* · [`e0300be`](https://github.com/eQuantic/equantic-os/commit/e0300be)

Mesa draws with llvmpipe in place of softpipe: shaders are compiled to x86_64 code with LLVM 23,
built from source as one shared library with the X86 target only, and the drawing is spread over
every core. The compositor reports `renderer=gles:llvmpipe` in QEMU and the GL client draws with it
too. LLVM's cross build needs tools that run on the build machine, so a new `llvm-native` recipe
builds them, with an `llvm-config` that describes the x86_64 LLVM for Mesa's build; forge now gives
CMake projects a toolchain file, and refuses to assemble an image that holds code for another
machine. The first boot with llvmpipe found a defect in the compositor: it queued frames without
waiting for them to be drawn when KMS cannot wait itself, which softpipe's synchronous drawing had
hidden; it now waits. See [Graphics](Graphics#the-compositor).

## Milestone 7a: text on the desktop

*December 13, 2026* · [`bb5a8ef`](https://github.com/eQuantic/equantic-os/commit/bb5a8ef)

The compositor draws text, with cosmic-text in Rust, from the fonts under `/usr/share/fonts`, and the
desktop image ships Inter, the typeface the design system names for the interface. Its first text is
a label, "eQuanticOS" in Inter SemiBold, at the bottom left of the desktop, behind every window. The
desktop test requires the font system to have chosen Inter and holds the label's region to a
reference picture, so another string, size, weight or face fails it; a screen step can now name such
a `golden`. A system with no font no longer brings the compositor down. In a git worktree, `./eqos`
builds into the main checkout's `out/`. See [Graphics](Graphics#text).

## Milestone 6b: clients on the GPU path

*December 13, 2026* · [`017873b`](https://github.com/eQuantic/equantic-os/commit/017873b)

Clients can draw with EGL and OpenGL ES in their own windows, through Mesa's Wayland platform on
libwayland 1.26, and hand over dma-bufs, which the compositor imports into OpenGL ES through
linux-dmabuf. The `desktop` test now stacks three windows: a wl_shm one, a dma-buf one from a client
that allocates its own buffer on the display device, and one drawn with OpenGL ES, and reads all three
back from the screen before the click goes to the GL client. The compositor reports the kind of buffer
each window sent. New recipes: libffi, wayland, wayland-protocols and `eqos-probes`; the toolbox builds
its own `wayland-scanner`. forge now checks overlay shell scripts with `sh -n`, after a broken
`boot-check` cost a test its full timeout. See [Graphics](Graphics#clients).

## Milestone 6a: drawing with OpenGL ES

*December 13, 2026* · [`ae50e3d`](https://github.com/eQuantic/equantic-os/commit/ae50e3d)

The compositor draws with OpenGL ES through Mesa 26.3.2: GBM allocates the buffers the display
scans out, EGL and Smithay's `GlesRenderer` draw into them, and Smithay's `DrmCompositor` flips them.
Mesa is built with softpipe only, so on QEMU's virtio-gpu GBM falls back to `kms_swrast` and the same
path runs in every test. The compositor reports its renderer, and the `desktop` test requires
`renderer=gles:` before it reads the window, the pointer and the click back as before; the colours
come out exact. `gcc-runtime` now ships `libstdc++` too, and pixman left with the software renderer.
See [Graphics](Graphics).

## Milestone 5b: our own compositor

*December 13, 2026* · [`07341ba`](https://github.com/eQuantic/equantic-os/commit/07341ba)

`eqos-compositor`, eQuanticOS's own Wayland compositor in Rust on Smithay, drives the display through
KMS and draws in software (pixman on dumb buffers, no Mesa yet), with input through libinput,
keymaps through xkbcommon and devices through libseat. It shows windows centred, follows the pointer
and gives the keyboard to the window clicked. The `desktop` test drives it like a person: a Wayland
client shows a window, forge reads it back from the screen, moves the pointer through QEMU's tablet
and reads the arrow back, then clicks, and the click must reach the client. New recipes: pixman,
libevdev, mtdev, libinput, libxkbcommon, xkeyboard-config, seatd and `eqos-desktop`, the first
built from this repository (`local`) and the first in Rust. `kms-probe` gave way to the compositor.
See [Graphics](Graphics) and [Testing](Testing#checking-the-screen).

## Milestone 5a: pixels on screen

*December 13, 2026* · [`3a22b3a`](https://github.com/eQuantic/equantic-os/commit/3a22b3a)

The kernel drives the display through modesetting, with DRM and virtio-gpu, and libdrm 2.4.134 is
built. `kms-probe` sets the display's preferred mode and paints four quadrants, and the new `desktop`
image's test reads the screen back from QEMU through QMP and fails unless each quadrant shows its
colour. Its first run caught the screenshot reading q35's default VGA instead of virtio-gpu. See
[Graphics](Graphics) and [Testing](Testing#checking-the-screen).

## Milestone 4: signed updates over HTTPS

*December 13, 2026* · [`810c577`](https://github.com/eQuantic/equantic-os/commit/810c577)

systemd-sysupdate downloads releases over HTTPS and installs nothing unless the `SHA256SUMS`
manifest carries a valid signature from the release key and every file matches it. The system gains
networkd with DHCP, resolved with no built-in fallback DNS, GnuPG 2.5.24 and its five libraries, and
Mozilla's CA set in `/usr`. forge makes the development keys and the test CA, signs manifests, and
runs the scenarios against a real HTTPS server, handing the guest its URL and CA as systemd
credentials over SMBIOS. New scenarios: `untrusted-signature` and `corrupt-download`. See
[Updates and Rollback](Updates) and [Network and Trust](NetworkAndTrust).

## Milestone 3b: atomic A/B updates with automatic rollback

*December 13, 2026* · [`555e892`](https://github.com/eQuantic/equantic-os/commit/555e892)

systemd-sysupdate installs a new version into the free `/usr` slot and its UKI with three tries. A
version that boots clean is blessed and kept; one that fails three times is abandoned, and
systemd-boot returns to the previous version. `equanticos-health-check` decides what clean means
without D-Bus, and a closing `disable *` preset keeps systemd from enabling units nobody chose. The
first scenarios: `update` and `rollback`. See [Updates and Rollback](Updates#boot-counting).

## Milestone 3a: a GPT disk through UEFI

*December 13, 2026* · [`082b311`](https://github.com/eQuantic/equantic-os/commit/082b311)

The `disk` image: a GPT disk made by systemd-repart, with an ESP, two `/usr` slots (erofs, read-only)
and an ext4 root. It boots through OVMF, systemd-boot and a UKI built by our systemd's `ukify`, with a
systemd initrd that mounts `/usr` from the slot the UKI names. See [Boot Process](BootProcess) and
[Disk Layout](DiskLayout).

## Milestone 2: systemd as PID 1

*December 13, 2026* · [`8425336`](https://github.com/eQuantic/equantic-os/commit/8425336)

systemd 262 boots the `base` image clean, with util-linux's libraries under it. `boot-check` waits for
`systemctl is-system-running --wait` and reports `running` or every failed unit with its journal.
See [Testing](Testing#boot-check).

## Milestone 1: a bootable base built from source

*December 11, 2026* · [`2f5d8df`](https://github.com/eQuantic/equantic-os/commit/2f5d8df)

forge, the toolbox, and the first recipes: Linux 7.3.8, glibc 2.44 and busybox, cross-compiled from
an arm64 host to x86_64 and booted in QEMU by the `minimal` image, whose test passes on the marker
its `/init` prints. Every source pinned by sha256, merged `/usr` enforced. See
[Getting Started](GettingStarted) and [Recipes](Recipes).
