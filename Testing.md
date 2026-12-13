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
| `[test.display]` | check what the image draws on its screen ([below](#checking-the-screen)) |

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
EQUANTICOS_BOOT_OK init="systemd 262 (262.2)" kernel=7.3.8 state=running usr=erofs:equanticos_0.1 root=ext4 loader=systemd-boot net=10.0.2.15/24
```

or, when the state is not `running` or a fact is wrong:

```
EQUANTICOS_BOOT_FAIL state=degraded problems: not-booted-by-systemd-boot ...
```

followed by every failed unit and the last lines of its journal, so a failure can be fixed without a
rerun.

What it checks depends on files the image's overlay puts in `/etc/equanticos/`:

| File | Checks |
|---|---|
| `expect-disk` | `/usr` is erofs, mounted from a usr slot; `/` is ext4; systemd-boot booted it (its `LoaderInfo` EFI variable) |
| `expect-network` | DHCP gave an IPv4 address within 30 seconds |
| `expect-display` | `kms-probe` set a mode and drew ([Graphics](Graphics)) |

A new kind of fact goes the same way: a file that says the image expects it, a check in
`boot-check`, and a word in `problems` when it fails.

## Checking the screen

A console line saying "I drew" proves nothing about the screen. `[test.display]` reads the screen
back from QEMU's display device and checks its pixels:

```toml
[test.display]
after = "EQUANTICOS_KMS_OK"
pixels = [
    { at = [0.25, 0.25], rgb = "#e0352b" },
    { at = [0.75, 0.25], rgb = "#2bb24c" },
    { at = [0.25, 0.75], rgb = "#1e5eff" },
    { at = [0.75, 0.75], rgb = "#f5f5f7" },
]
```

With it, QEMU boots with a virtio-gpu display (and no default VGA, which would otherwise be the
screen read) and a QMP socket. When `after` reaches the console, forge takes a `screendump`, and the
test fails unless each pixel is within `tolerance` (8 by default) of its colour in every channel.
Positions are fractions of the screen, so the check holds whatever mode the guest chose. It retries
for a few seconds, since the host may show a frame late, and the test also fails if `after` never
came. The screenshot stays in `out/images/<image>/screen.ppm`.

## Scenarios

A disk image can also have `[[scenario]]`s: several boots in one QEMU run, the guest rebooting
itself, each scenario with ordered `steps` that must all reach the console in order. They test
updates and rollbacks, and [Updates and Rollback](Updates#the-scenarios) describes them.

## When a test fails

forge prints the line that failed it, or the step it was waiting for when it timed out, and the path
of the log. Reading the log from the bottom is usually enough: `boot-check` prints the failed units
with their own words.
