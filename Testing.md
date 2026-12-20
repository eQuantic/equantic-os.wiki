# Testing

> 🌐 This page in: **English** · [Português](Testing-pt-BR) · [Español](Testing-es) · [Français](Testing-fr) · [Deutsch](Testing-de)

**The proof is a boot.** A change to a recipe, an image or forge is done when `./eqos test <image>`
passes, not when it compiles. A test boots the image in QEMU, headless, and reads its serial console
line by line. It passes only when the image itself prints its pass marker and then powers off.

```bash
./eqos test base
```

```bash
./eqos test disk --only rollback
```

`--only` runs one test of an image: `boot` for the single-boot test, or a scenario's name.

## The single-boot test

```toml
[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Field | Meaning |
|---|---|
| `pass` | the boot passes only when this text reaches the console |
| `fail` | any of these on the console fails the boot at once |
| `timeout_secs` | how long to wait for `pass` |
| `cmdline` | added to the kernel command line for test boots |
| `[[test.display]]` | steps that check the image's screen and drive its pointer ([below](#checking-the-screen)) |

After `pass`, QEMU must exit cleanly: the image powers itself off. A test that passes its marker but
leaves QEMU running, or exits with an error, fails. Every line of the console is written to
`out/images/<image>/boot.log`.

A disk image boots with `-snapshot`, so the disk stays as built, and gets the extra command line
through SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), because its command line is sealed inside
its UKI.

## boot-check

`equanticos.test=1` on the command line is what turns a boot into a test boot. In the systemd
images, `equanticos-boot-check.service` runs `/usr/lib/equanticos/boot-check` once the boot is over.
It waits for `systemctl is-system-running --wait`, gathers facts, prints one line and, in a test
boot, powers the machine off:

```
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot bus=active logind=active activatable=yes net=10.0.2.15/24
```

or, when the state is not `running` or a fact is wrong:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

preceded by every failed unit and the last lines of its journal, so a failure can be fixed without a
rerun: a test stops reading the console at the verdict's line, and anything printed after it would
not reach the test's log.

Every systemd image reports its system bus and logind (`bus=active logind=active`), and whether the
bus knows the services it can start on demand (`activatable=yes`); a boot where any of the three is
missing fails. What else it checks depends on files the image's overlay puts in
`/etc/equanticos/`:

| File | Checks |
|---|---|
| `expect-disk` | `/usr` is erofs, mounted from a usr slot; `/` is ext4; systemd-boot booted it (its `LoaderInfo` EFI variable) |
| `expect-network` | DHCP gave an IPv4 address within 30 seconds |
| `expect-desktop` | in a test boot, the compositor runs in a logind session on seat0 and VT 1, of type `wayland` and active, whose user bus answers; three probe clients showed their windows, the GL one received the test's click, the top bar's clock showed the system's time, the dma-buf one received the close its frame sent, and the software one was maximised and restored, the last two waited for up to three minutes each while the screen steps run ([Graphics](Graphics#the-proof)) |

A new kind of fact goes the same way: a file that says the image expects it, a check in
`boot-check`, and a word in `problems` when it fails.

## Checking the screen

A console line saying "I drew" proves nothing about the screen. `[[test.display]]` steps read the
screen back from QEMU's display device, check its pixels, and drive the guest's pointer:

```toml
[[test.display]]
wait = "EQUANTICOS_WINDOW_MAPPED app_id=eqos-probe-client"
pixels = [
    { at = [0.05, 0.05], rgb = "#0f2540" },  # the desktop
    { at = [0.30, 0.30], rgb = "#80b85c" },  # the window
]
pointer = [0.5, 0.5]

[[test.display]]
wait = "EQUANTICOS_POINTER"
pixels = [{ at = [0.5, 0.5], offset = [2, 6], rgb = "#ffffff" }]  # inside the arrow
click = "left"

[[test.display]]
wait = "EQUANTICOS_CLIENT_CLICK button=272"
```

| Field | Meaning |
|---|---|
| `wait` | the step runs when this text reaches the console |
| `pixels` | each pixel must be within `tolerance` of its colour in every channel |
| `at`, `offset` | where: fractions of the screen, plus a fixed number of pixels for something of a fixed size drawn there |
| `tolerance` | per channel, 8 by default |
| `golden` | `{ at = [x, y], size = [w, h], file = "<path>" }`: the region at that pixel, that size, must match the PPM file (relative to the repository's root) within `tolerance`; with `FORGE_UPDATE_GOLDENS=1` the region is written to the file instead |
| `pointer` | after the check, move the pointer here, as fractions of the screen |
| `click` | after the check and the move, press and release `left`, `right` or `middle` |
| `clicks` | how many times to click, 1 by default: 2 is a double-click |
| `drag_to` | after the move, press the left button, move the pointer to this point (fractions of the screen) in ten steps, and release it; the drag starts at `pointer` |
| `hold` | with `drag_to`, keep the button down at the end of the drag, so that later steps read the screen while it is held |
| `release` | after the step's check and move, release the button a `hold` kept down; a step refuses a drag or a click while it is held |
| `keys_up` | after the check, the move and a release, let go of these keys, QEMU's names (`alt`, `shift`, `ctrl`, `esc`), which an earlier step put down; refused for a key that is not down |
| `keys_down` | then put these keys down, before the step's drag or click, and keep them down for a later step's `keys_up`; refused for a key already down. The step after can wait for the guest to report them before it drags: a compositor that reads input late may take the keyboard's events after the tablet's |

With steps, QEMU boots with a virtio-gpu display (and no default VGA, which would otherwise be the
screen read), a virtio keyboard and tablet, and a QMP socket. The steps run in order, each on its own
line of the console: forge takes a `screendump` and checks the pixels, retrying for a few seconds
since the host may show a frame late, then sends the pointer and button through QMP's
`input-send-event`. A click is held 50 ms, and the two clicks of a double-click are 150 ms apart, as
a hand would send them. The test fails if a pixel is wrong, naming the pixel and what it found, or if a
step's line never came. When the first screenshot and the last disagree on what is wrong, both are
named: the guest may finish its boot and power off while a step waits, and the last screenshot is
then black, or cannot be taken at all. The last screenshot stays in `out/images/<image>/screen.ppm`.

Every screen step also leaves its own picture, in `out/images/<image>/screens/`, numbered in order:
the screen as the step found it, before its pointer moved, with each pixel it read ringed and each
reference picture's region framed, green where the check held and red where it did not. A failing
step keeps the screenshot its check first failed on. `screens/index.html` walks through the steps:
each one's marker, what it did or why it failed, what every check expected and found, and its
picture. It is written again after every step, so a test that stops half way leaves it up to there,
and forge prints where it is at the end of the test (`screens out/images/desktop/screens/index.html`).
The pictures are PNG, a few tens of kilobytes each.

The desktop test's step that rests the pointer on a window's side, with the side lit, the ↔ pointer
and the three pixels it read:

![The desktop test's screen step 16, its three checks ringed in green](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-passed.png)

The same test's fifth step with the desktop's colour expected wrong on purpose: the pixel read at
64,40 is ringed in red and the others in green, and the inactive bar's reference picture, which
the step never reached, is not marked:

![The desktop test's screen step 5 failing, its wrong pixel ringed in red](https://raw.githubusercontent.com/wiki/eQuantic/equantic-os/images/testing/screen-step-failed.png)

A reference picture (`golden`) holds what a pixel check cannot: that the screen shows a given text,
in a given face and size. It is the compositor's own output, written once with
`FORGE_UPDATE_GOLDENS=1 ./eqos test <image>`, looked at, and committed beside the image
(`images/desktop/golden/`). A failure names how many pixels differ and the first of them. Rewrite the
file only when the change means it: the reference is the proof that nothing else moved.

The guest says when to look. The compositor prints its markers at the vblank of the frame that shows
what they say ([Graphics](Graphics#the-compositors-markers)), so the screenshot taken on the line
shows it.

## Trying the desktop over VNC

`./eqos run desktop --display` ([Commands](Commands#run)) is how a person tries the desktop, and
`scripts/check-desktop-over-vnc.py` boots it the same way and checks it from the host. It runs that
command in a terminal of its own and reads the address and the password forge prints, then, as a VNC
client on the host:

1. requires the server to refuse a wrong password and to offer no other authentication, the port to
   be closed on the host's outward address, and `./eqos screen --url` to give the address and the
   password forge printed;
2. waits until the screen shows the session as it starts outside a test boot: the top bar's glass,
   the software probe's window, the dma-buf probe's window on top of it, and a running dot under each
   of the dock's two tiles;
3. drags the dma-buf window by its bar to the left edge and holds it there until the left half's
   preview shows, as a person waits for it, then lets go: the window fills the left half and the snap
   assist dims the right one;
4. presses Escape: the right half is no longer dimmed.

Then it types `systemctl poweroff` on the console and requires `./eqos` to exit with status 0. A
check that never matches fails with the colour it read at each wrong point and the screenshot. Every
screenshot and the console's log stay in `out/images/desktop/vnc/`.

```bash
scripts/check-desktop-over-vnc.py
```

It needs Docker, Python 3 and `openssl`: VNC's password authentication encrypts the server's
challenge with DES, which Python lacks. CI runs only its `--self-test`, which checks that encryption
against FIPS 81's example; the boot is the author's to run when `run`, `./eqos` or the desktop's
session changes.

## Scenarios

A disk image can also have `[[scenario]]`s: several boots in one QEMU run, the guest rebooting
itself, each scenario with ordered `steps` that must all reach the console in order. They test
updates and rollbacks, and [Updates and Rollback](Updates#the-scenarios) describes them.

## When a test fails

forge prints the line that failed it, or the step it was waiting for when it timed out, and the path
of the log. Reading the log from the bottom is usually enough: `boot-check` prints the failed units
with their own words.
