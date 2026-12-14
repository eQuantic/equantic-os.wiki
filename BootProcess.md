# Boot Process

> 🌐 This page in: **English** · [Português](BootProcess-pt-BR) · [Español](BootProcess-es) · [Français](BootProcess-fr) · [Deutsch](BootProcess-de)

This page follows the `disk` image from power-on to a running system. It is the path the OS will
take on real hardware. The initramfs images (`minimal`, `base`, `desktop`) skip the first half:
QEMU loads their kernel and initramfs directly, and systemd starts from the initramfs as PID 1.

## The chain

```
UEFI firmware
 └─ systemd-boot          EFI/BOOT/BOOTX64.EFI on the ESP
     └─ UKI               EFI/Linux/equanticos_<version>.efi
         ├─ kernel
         ├─ initrd        systemd, udev, mount tools
         └─ cmdline       mount.usr=PARTLABEL=equanticos_<version> ...
             └─ systemd in the initrd: mounts / and /usr, switches root
                 └─ systemd, PID 1 of the real system
```

### 1. Firmware

UEFI reads the GPT, finds the EFI System Partition (ESP) and runs its fallback loader,
`EFI/BOOT/BOOTX64.EFI`, which is systemd-boot. In QEMU the firmware is OVMF; its variable store
lives next to the disk (`out/images/disk/efivars.fd`), so boot entries persist across runs as on a
real machine.

### 2. systemd-boot

`loader/loader.conf` says `timeout 0` and `editor no`: no menu, no editing the command line.
systemd-boot lists the UKIs in `EFI/Linux/`, sorts them by version, and boots the newest one that
still has tries left ([boot counting](Updates#boot-counting)). It leaves its name in the
`LoaderInfo` EFI variable, which is how `boot-check` knows the machine really booted through it.

### 3. The UKI

A **unified kernel image** is one EFI executable holding the kernel, the initrd, the kernel command
line and `os-release`, built by systemd's `ukify` around systemd's EFI stub. Because the command line
is inside it, a UKI cannot be talked into mounting something else, and each version's UKI names its
own `/usr`:

```
root=PARTLABEL=equanticos-root rootfstype=ext4 rw
mount.usr=PARTLABEL=equanticos_0.1 mount.usrfstype=erofs mount.usrflags=ro
console=ttyS0 panic=-1
```

So switching versions is booting another UKI, and leaving a bad version is booting the old one.

Test boots add to the command line through SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), which
the stub appends while Secure Boot is off. The same SMBIOS strings carry systemd credentials
(`io.systemd.credential.binary:<name>=<base64>`), which the update tests use to hand the guest the
update server's address.

### 4. The initrd

The initrd is small and has one job: find the root and `/usr` partitions, mount them, and hand over.
It holds glibc, util-linux's libraries, busybox and systemd, with `/init` linked to systemd and
`/etc/initrd-release` telling systemd it is an initrd. udev creates `/dev/disk/by-partlabel/*` (it
reads labels through libblkid), systemd mounts `/sysroot` and `/sysroot/usr` from the labels on the
command line, and switches root.

The initrd needs users and groups its units name (`systemd-journal`, ...). Nothing runs in it to
create them, so the build writes its `/etc/passwd` and `/etc/group` with the toolbox's
`systemd-sysusers --root`, which only reads `sysusers.d` and writes files.

### 5. The running system

systemd, now PID 1 of the real system, starts `multi-user.target`:

- `/` is the ext4 root partition: `/etc`, `/var`, `/home`.
- `/usr` is the read-only erofs slot the UKI named: the whole OS.
- `systemd-gpt-auto-generator` finds the ESP and mounts it at `/boot`.
- systemd-networkd and systemd-resolved bring the network up ([Network and Trust](NetworkAndTrust)).
- dbus-broker runs the system bus, and logind starts on it.
- `systemd-boot-check-no-failures.service` runs before `boot-complete.target`, which decides whether
  this boot counts ([Updates](Updates#boot-counting)).
- In a test boot, `boot-check` reports the state and powers off ([Testing](Testing#boot-check)).

## First boot

The root partition comes out of the build with only what the overlays put in `/etc`. On the first
boot systemd
applies presets ([Images](Images#presets)), writes `/etc/machine-id`, and creates users from
`sysusers.d`. `systemd-firstboot` is masked: its questions (locale, time zone, root password) will
be the eQuanticOS onboarding.
