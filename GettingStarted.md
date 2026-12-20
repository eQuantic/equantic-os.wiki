# Getting Started

> 🌐 This page in: **English** · [Português](GettingStarted-pt-BR) · [Español](GettingStarted-es) · [Français](GettingStarted-fr) · [Deutsch](GettingStarted-de)

## What you need

- **Docker.** Everything else (the cross compilers, Rust, meson, QEMU, the UEFI firmware) runs
  inside the build container, the [toolbox](Toolbox).
- About **20 GB** free for downloads, packages and images, and a machine with at least 16 GB of
  memory: builds run in a 12 GB tmpfs inside the container.

The host may be an Apple Silicon Mac. The toolbox runs natively on the host's architecture and
cross-compiles to x86_64, which is much faster than emulating x86_64.

## Get the source

```bash
git clone git@github.com:eQuantic/equantic-os.git
```

```bash
cd equantic-os
```

## The first build

```bash
./eqos test minimal
```

The first run builds the toolbox image, then every component the `minimal` image needs: the Linux
kernel, glibc and busybox. That takes a while the first time (the kernel and glibc are most of it).
Then forge packs them into an initramfs, boots it in QEMU and watches the serial console:

```
  test    equanticos.test=1
          | EQUANTICOS_BOOT_OK ...
  step 1/1  EQUANTICOS_BOOT_OK ...
  PASS
```

`PASS` means the image printed its pass marker and then powered itself off. Anything else (a
kernel panic, a failure marker, a timeout) fails the command with the line that failed it.

A second run takes seconds: a component is rebuilt only when its recipe or something it depends on
changes ([how that is decided](Recipes#the-build-key)).

## The other images

| Image | What it boots | First run |
|---|---|---|
| `minimal` | a busybox shell script as PID 1, from an initramfs | kernel, glibc, busybox |
| `base` | systemd as PID 1, from an initramfs | adds util-linux, systemd and dbus-broker |
| `disk` | a GPT disk through UEFI, with A/B `/usr` slots, then the update scenarios | adds TLS, curl, GnuPG; about 5 minutes of boots |
| `desktop` | `base` plus the compositor and a Wayland client, driven with the pointer and checked on the screen | adds Mesa, libinput, xkbcommon, seatd and the compositor (Rust) |

```bash
./eqos test base
```

```bash
./eqos test disk
```

[Images](Images) describes each one, and [Testing](Testing) what each test checks.

## Boot one yourself

```bash
./eqos run base
```

The serial console comes to your terminal. Outside a test boot there is a root shell on it. `Ctrl-A
X` quits QEMU.

`./eqos run disk` boots the disk image for real: unlike a test boot, what changes on the disk stays.

### Try the desktop

```bash
./eqos run desktop --display
```

Before the boot, it prints the screen's address and a password made for this boot. On a Mac, run the
`open` line it prints: Screen Sharing opens the screen. Any VNC viewer will do elsewhere. Once the
boot's log has scrolled those lines away, `./eqos screen` from another terminal opens it again.

The desktop shows its top bar, its dock and two windows to try: drag one by its bar, snap it to a
side or a corner, resize it from an edge, minimise it to the dock and bring it back. Closing a window
ends its app until the next boot. The console stays in the terminal, with its root shell, and `Ctrl-A
X` quits.

## Where things land

Everything forge makes goes in `out/`, which is never committed:

| Path | What |
|---|---|
| `out/sources/` | downloaded source tarballs, kept after the first download |
| `out/pkgs/` | built packages, `<name>-<key>.tar.zst` |
| `out/logs/` | the full output of each recipe's last build |
| `out/images/<image>/` | the kernel, initramfs or disk, the boot logs and screenshots |
| `out/keys/` | development signing keys and the test CA ([Updates](Updates#keys)) |

When a recipe fails, forge prints the last lines of its log, and the whole log is in
`out/logs/<recipe>.log`.

## Next

The [Tutorial](Tutorial) adds a component to the system and proves it with a boot.
