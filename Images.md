# Images

> 🌐 This page in: **English** · [Português](Images-pt-BR) · [Español](Images-es) · [Français](Images-fr) · [Deutsch](Images-de)

An **image** is a bootable system made of packages: `images/<name>/image.toml` says which recipes
go in, in which order, with which files on top and which kernel command line, and how its boot is
tested.

## The images

| Image | PID 1 | Boots from | Its test passes when |
|---|---|---|---|
| `minimal` | a busybox shell script | initramfs | `/init` runs glibc itself |
| `base` | systemd | initramfs | `systemctl is-system-running --wait` says `running`: no unit failed, and the system bus and logind are up |
| `disk` | systemd | a GPT disk, through UEFI | as `base`, plus `/usr` is erofs from a usr slot, root is ext4, systemd-boot booted it and DHCP gave an address; then its [update scenarios](Updates#the-scenarios) |
| `desktop` | systemd | initramfs | as `base`, plus [the compositor](Graphics) in a logind session on seat0 and VT 1, drawing with OpenGL ES, its top bar and its dock on glass, their tint following what is behind them, three clients' windows (wl_shm, linux-dmabuf, EGL) in its frames, the pointer and the click, apps switched from the dock, two windows side by side from the snap assist, resized together by the side they share, and a window dragged, closed, snapped to a half and a quarter and dragged back out, pulled against a side with its guide and dragged off it with Alt held, minimised to the dock and back, maximised and restored, placed from the window menu on its maximise control and with Super's keys, each checked on the screen |

Each one builds on the one above it, and each exists because it proves something the others do not.

## image.toml

```toml
name = "base"
kernel = "linux"
# busybox before systemd: where both ship a tool (init, poweroff, halt...)
# systemd's must win.
packages = ["filesystem", "glibc", "gcc-runtime", "util-linux", "busybox", "systemd"]
cmdline = "console=ttyS0 panic=-1"
strip_dev = true

[test]
pass = "EQUANTICOS_BOOT_OK"
fail = ["EQUANTICOS_BOOT_FAIL", "Kernel panic", "Freezing execution"]
timeout_secs = 300
cmdline = "equanticos.test=1"
```

| Field | Meaning |
|---|---|
| `name` | must be the folder's name |
| `kernel` | the recipe that installs `/boot/vmlinuz` |
| `packages` | recipes unpacked into the root filesystem, **in this order**: a later package overwrites an earlier one's files |
| `cmdline` | the kernel command line; in a disk image `@VERSION@` becomes the image's version |
| `overlays` | folders, relative to `images/`, copied over the root filesystem in order; the default is the image's own `overlay/` |
| `strip_dev` | drop headers, static libraries and object files, man and info pages, and documentation |
| `[disk]` | present for a [GPT disk image](DiskLayout); absent for a kernel and initramfs |
| `[test]` | the single-boot test ([Testing](Testing)) |
| `[[scenario]]` | multi-boot tests of a disk image ([Updates](Updates#the-scenarios)) |

Every dependency of a listed package is built, but only the packages listed go into the image. A
library some package needs at run time must be listed too: the `disk` image lists zlib, xz, OpenSSL
and curl because systemd-sysupdate loads them.

## Overlays

An overlay is a tree of files copied over the root filesystem after the packages: units, presets,
scripts, configuration. Images share them: `disk` and `desktop` both start from `base/overlay` and
add their own.

forge checks every shell script in an overlay with `sh -n` before copying it: a script that does not
parse fails the build, instead of failing at boot and leaving a test to wait out its timeout.

An image holds x86_64 code only. Once its packages and overlays are in place, forge reads the header
of every file in the root filesystem and fails when an ELF file is built for another machine, naming
it: a tool built for the build machine (`llvm-native`) or a library of the toolbox would otherwise
reach the image and fail only when something runs it. Device firmware, under `/usr/lib/firmware`, is
left out: it is code for the devices' own processors.

What `base/overlay` holds:

| File | Why |
|---|---|
| `/init` | a link to systemd, for booting from an initramfs |
| `etc/systemd/system/default.target` | `multi-user.target` |
| `getty.target`, `systemd-firstboot.service` | masked: there is no `agetty` yet, and the first-boot questions will be eQuanticOS's onboarding |
| `equanticos-console.service` | a root shell on the serial console, outside test boots |
| `equanticos-boot-check.service` and `usr/lib/equanticos/boot-check` | reports the boot's state on the console ([Testing](Testing#boot-check)) |
| `usr/lib/systemd/system-preset/` | which units are enabled ([below](#presets)) |
| `usr/lib/systemd/network/89-equanticos-ethernet.network` | DHCP on wired networks ([Network and Trust](NetworkAndTrust)) |
| `etc/nsswitch.conf` | name lookups through systemd-resolved |

What `desktop/overlay` adds:

| File | Why |
|---|---|
| `etc/equanticos/expect-desktop` | `boot-check`'s desktop facts, in a test boot ([Testing](Testing#boot-check)) |
| `multi-user.target.wants/eqos-compositor.service` | the compositor starts on every boot |
| `equanticos-session.service` | outside a test boot, once the compositor is ready, hands its Wayland socket to the session's user manager and starts `equanticos-session.target` there |
| `etc/systemd/user/equanticos-session.target` | the session's own target: it binds `graphical-session.target` and wants `xdg-desktop-autostart.target` |
| `etc/xdg/autostart/eqos-probe-client.desktop`, `eqos-probe-dmabuf.desktop` | the windows an interactive boot opens, made into user units by systemd's XDG autostart generator: the software probe's, then the dma-buf probe's |
| `etc/systemd/user/app-eqos\x2dprobe\x2ddmabuf@autostart.service.d/` | opens the dma-buf window once the software one is drawn, so it lands on top of the larger one |

So `./eqos run desktop --display` ([Commands](Commands#run)) shows the top bar, the dock with two
apps and their two windows. A test boot starts none of them: its own clients, started by
`boot-check`, are the only windows, in the order the test drives them.

### Presets

systemd enables units on first boot from presets, and it ships no closing `disable *`: without
one, the first boot would enable every unit that has an `[Install]` section, the automatic update
and reboot timers included. `99-equanticos-default.preset` is that `disable *`, so a unit runs only
when a preset or an overlay enables it. `10-equanticos.preset` disables
`systemd-networkd-wait-online`, so the boot never waits for the network.

## How an image is assembled

`./eqos image <name>` builds every package it needs, then:

- **Kernel and initramfs** (`minimal`, `base`, `desktop`): the packages and overlays are unpacked
  into a tree, which becomes `out/images/<name>/initramfs.cpio.gz` next to `vmlinuz`.
- **Disk** (`disk`): the same tree is split into `/usr` and the rest, `/usr` becomes an erofs image,
  a systemd initrd and a UKI are built, and systemd-repart writes a GPT disk,
  `out/images/disk/disk.raw`. [Disk Layout](DiskLayout) tells the whole of it.

The tools that write filesystems (systemd-repart, mkfs.erofs, mkfs.ext4, mkfs.vfat,
systemd-sysusers) come from the toolbox. They only write files; none of them ships in the image.
