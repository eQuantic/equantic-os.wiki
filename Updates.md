# Updates and Rollback

> 🌐 This page in: **English** · [Português](Updates-pt-BR) · [Español](Updates-es) · [Français](Updates-fr) · [Deutsch](Updates-de)

eQuanticOS updates the whole OS at once. A new version is written beside the running one, booted,
and kept only if it boots clean. If it does not, the machine goes back to the version before on its
own, with no one at the keyboard.

## A release

A release is two files for one version, served over HTTPS next to a signed manifest:

| File | What |
|---|---|
| `equanticos_<version>.usr-x86-64.raw` | the `/usr` erofs image |
| `equanticos_<version>.efi` | the UKI that boots it |
| `SHA256SUMS` | the sha256 of every file in the folder |
| `SHA256SUMS.gpg` | a detached OpenPGP signature of `SHA256SUMS` |

The production location is `https://updates.equantic.tech/os/x86-64/`.

## Installing a version

**systemd-sysupdate** does the work, driven by two transfer files in `/usr/lib/sysupdate.d/`:

- `10-usr.transfer` writes the `/usr` image into a usr partition: the one labelled `_empty`, or
  the oldest version, **never** the one running (`ProtectVersion=%A`).
- `20-uki.transfer` writes the UKI into the ESP's `EFI/Linux/`, as
  `equanticos_<version>+3-0.efi`: three tries left, none spent. It keeps two UKIs, this version and
  the one before.

Both have `Verify=yes`. Before downloading anything else, sysupdate fetches `SHA256SUMS` and its
signature and checks the signature with gpg against `/usr/lib/systemd/import-pubring.pgp`, the keys
of the version that is running. Then every file it downloads must match the manifest. A bad
signature stops it before any image is fetched; a file that does not match stops it before the UKI
is written, so nothing will boot the partial `/usr`.

While a partition is being written, its GPT type is a derived "partial" type that nothing mounts. A
failed download leaves it that way, and the next run reclaims it.

## Boot counting

A new version arrives with three tries in its UKI's file name. From there, the boot loader and two
units decide its fate:

1. systemd-boot boots the newest entry with tries left, and spends one by renaming the file
   (`+3-0` becomes `+2-1`).
2. `boot-complete.target` is reached only when `equanticos-health-check.service` succeeds: no unit
   has failed. (systemd's own `systemd-boot-check-no-failures` asks over D-Bus, which the image does
   not have yet.)
3. When it is reached, `systemd-bless-boot` removes the counter (`equanticos_0.2.efi`): the version
   is kept for good.
4. A version whose boots never complete runs out of tries (`equanticos_0.2+0-3.efi`), and
   systemd-boot sorts it behind the previous version, which boots again.

The UKI is installed writable (`Mode=0644`) on purpose: systemd-boot does not count tries on a
read-only file.

## Nothing runs unasked

systemd ships timers that check for updates and reboot into them. No image enables them: every unit
is disabled unless a preset names it ([Images](Images#presets)). When updates run, and how a person
is asked, will be part of the desktop.

## Keys

The manifest's signature is the root of trust for updates. forge keeps the keys it makes in
`out/keys/`, which is never committed:

| File | Role |
|---|---|
| `release.secret.pgp` | signs release manifests; its public half becomes every image's `import-pubring.pgp` |
| `untrusted.secret.pgp` | a key no image trusts, for the `untrusted-signature` scenario |
| `tls/` | the test CA and the test update server's certificate (for `10.0.2.2`) |

`release.secret.pgp` is a **development key**, made on the first build of the developer's machine.
A release meant for others must be signed with a key kept off developer machines (in the release
pipeline's secrets, for one), and ship that key's public half instead.

The gpg homes forge uses live in the build tmpfs, never on the host disk: gpg-agent needs a socket,
and nothing of the key should stay there.

## The scenarios

The `disk` image's `[[scenario]]`s test all of the above. Each is one QEMU run in which the guest
reboots itself, with an HTTPS server in the toolbox serving releases forge built for it. The guest
sees the server as `10.0.2.2`, and learns its URL and the test CA through systemd credentials over
SMBIOS, so the image under test is the image that ships: nothing in it points at the test server.

| Scenario | Proves |
|---|---|
| `update` | 0.1 installs 0.2, boots it, and 0.2 is blessed |
| `rollback` | a 0.2 with a unit that always fails is abandoned after three boots, and 0.1 is back |
| `untrusted-signature` | a manifest signed by a key the image does not trust is refused before any download; slot B stays `_empty` |
| `corrupt-download` | a `/usr` image changed after signing fails its checksum; no UKI is written, and slot B keeps the partial type |

```toml
[[scenario]]
name = "untrusted-signature"
releases = [{ version = "0.2" }]
signing_key = "untrusted"
steps = [
    "state=running usr=erofs:equanticos_0.1",
    "EQUANTICOS_UPDATE_REFUSED stage=check running=0.1 ukis=equanticos_0.1.efi slots=_empty equanticos_0.1",
]
fail = ["EQUANTICOS_UPDATE installed", "EQUANTICOS_BOOT_FAIL", "Kernel panic"]
timeout_secs = 900
```

| Field | Meaning |
|---|---|
| `releases` | versions forge builds and serves; each may add `overlays` (the rollback release adds a unit that always fails) |
| `signing_key` | `release` (the default, trusted) or any other name, a key the image has never seen |
| `corrupt` | change a byte in the middle of each `/usr` image after signing |
| `steps` | texts that must reach the console in this order, across every boot |
| `fail` | any of these ends the scenario at once |

In a scenario boot, `boot-check` hands over to `/usr/lib/equanticos/scenario-step`, which installs
the test CA, points sysupdate at the test server, runs it, and reports what happened in one line:
`EQUANTICOS_UPDATE installed=<version>`, `EQUANTICOS_UPDATE_REFUSED stage=<check|install> ...` with
the UKIs and the slots it sees, or `EQUANTICOS_ROLLBACK_OK` once systemd-boot has gone back.
