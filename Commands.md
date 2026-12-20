# Commands

> 🌐 This page in: **English** · [Português](Commands-pt-BR) · [Español](Commands-es) · [Français](Commands-fr) · [Deutsch](Commands-de)

Every command goes through `./eqos`, from the repository root. It runs forge inside the
[toolbox](Toolbox) with the same arguments.

## list

```bash
./eqos list
```

Every recipe with its version, and `built` when the package for its current key exists.

## build

```bash
./eqos build <recipe>...
```

Builds the recipes and everything they depend on, in dependency order. A recipe whose package exists
for its current key says `cached` and is skipped. A failure prints the last 60 lines of the log; the
whole log is `out/logs/<recipe>.log`.

## image

```bash
./eqos image <image>
```

Builds every package the image needs and assembles it in `out/images/<image>/`: `vmlinuz` and
`initramfs.cpio.gz`, or `disk.raw` for a disk image.

## run

```bash
./eqos run <image>
```

```bash
./eqos run <image> --display
```

Assembles the image and boots it with the serial console in your terminal. Outside a test boot the
systemd images give a root shell there. `Ctrl-A X` quits QEMU. A disk image boots for real: what
changes on the disk and in the firmware's variables stays.

With `--display`, the image also gets a screen, a keyboard and a tablet (virtio-gpu, a virtio
keyboard and a virtio tablet), and QEMU serves the screen over VNC. Before the boot, forge prints the
address and a password made for this boot:

```text
  screen  vnc://localhost:5901  password k7mq2xae
          macOS: open 'vnc://:k7mq2xae@localhost:5901'
          later, from another terminal: ./eqos screen
```

On a Mac, the `open` line opens the screen in Screen Sharing; any VNC viewer will do. `./eqos`
publishes the port on the host's `127.0.0.1` alone, and only for `run --display`
([Toolbox](Toolbox#how-eqos-runs-it)). The console stays in the terminal, and `Ctrl-A X` still quits.

## screen

```bash
./eqos screen
```

```bash
./eqos screen --url
```

Opens the screen of the boot that `run --display` is serving, from another terminal, once the boot's
log has scrolled away the address forge printed. It runs on the host alone: it finds the toolbox's
container that publishes `EQOS_VNC_PORT`, reads the boot's password there, and opens
`vnc://:<password>@localhost:<port>` in Screen Sharing. With `--url`, or on a host without macOS's
`open`, it prints the address instead. With no such boot running, it says so and exits with status 1.

## test

```bash
./eqos test <image>
```

```bash
./eqos test <image> --only <boot|scenario>
```

Assembles the image, boots it headless and passes only when it prints its pass marker and powers off;
then runs each of its scenarios. `--only boot` runs the single-boot test, `--only <name>` one
scenario. Logs and screenshots go in `out/images/<image>/` ([Testing](Testing)).

## Environment

| Variable | Default | Meaning |
|---|---|---|
| `EQOS_WORK_SIZE` | `12g` | the size of the build tmpfs |
| `EQOS_VNC_PORT` | `5901` | the host's port for the screen of `run --display`, on `127.0.0.1` |
| `FORGE_UPDATE_GOLDENS` | unset | `1` writes each screen step's reference picture from the screen instead of comparing ([Testing](Testing#checking-the-screen)) |

In a git worktree, `./eqos` builds into the main checkout's `out/`: the downloads, the keys and the
packages, which are stored by their build keys, so a worktree reuses everything already built. Two
worktrees testing the same image at once share its `out/images/<image>`.
