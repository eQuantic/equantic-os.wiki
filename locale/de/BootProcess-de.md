# Bootvorgang

> 🌐 Diese Seite auf: [English](BootProcess) · [Português](BootProcess-pt-BR) · [Español](BootProcess-es) · [Français](BootProcess-fr) · **Deutsch**

Diese Seite folgt dem Image `disk` vom Einschalten bis zu einem laufenden System. Es ist der Weg, den
das Betriebssystem auf echter Hardware nehmen wird. Die initramfs-Images (`minimal`, `base`,
`desktop`) überspringen die erste Hälfte: QEMU lädt ihren Kernel und ihr initramfs direkt, und systemd
startet aus dem initramfs als PID 1.

## Die Kette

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

UEFI liest die GPT, findet die EFI System Partition (ESP) und führt ihren Fallback-Loader aus,
`EFI/BOOT/BOOTX64.EFI`, der systemd-boot ist. In QEMU ist die Firmware OVMF; ihr Variablenspeicher
liegt neben der Disk (`out/images/disk/efivars.fd`), sodass Boot-Einträge über Läufe hinweg bestehen
bleiben wie auf einem echten Rechner.

### 2. systemd-boot

`loader/loader.conf` sagt `timeout 0` und `editor no`: kein Menü, keine Bearbeitung der
Kommandozeile. systemd-boot listet die UKIs in `EFI/Linux/`, sortiert sie nach Version und bootet das
neueste, das noch Versuche übrig hat ([Boot-Zählung](Updates-de#boot-zählung)). Es hinterlässt seinen
Namen in der EFI-Variable `LoaderInfo`, woran `boot-check` erkennt, dass der Rechner wirklich darüber
gebootet hat.

### 3. Das UKI

Ein **Unified Kernel Image** ist eine einzige EFI-ausführbare Datei, die den Kernel, das initrd, die
Kernel-Kommandozeile und `os-release` enthält, gebaut von systemds `ukify` um systemds EFI-Stub
herum. Weil die Kommandozeile darin steckt, kann man ein UKI nicht dazu überreden, etwas anderes
einzuhängen, und das UKI jeder Version nennt sein eigenes `/usr`:

```
root=PARTLABEL=equanticos-root rootfstype=ext4 rw
mount.usr=PARTLABEL=equanticos_0.1 mount.usrfstype=erofs mount.usrflags=ro
console=ttyS0 panic=-1
```

Die Version zu wechseln heißt also, ein anderes UKI zu booten, und eine schlechte Version zu
verlassen heißt, das alte zu booten.

Test-Boots ergänzen die Kommandozeile über SMBIOS (`io.systemd.stub.kernel-cmdline-extra`), was der
Stub anhängt, solange Secure Boot aus ist. Dieselben SMBIOS-Strings tragen systemd-Credentials
(`io.systemd.credential.binary:<name>=<base64>`), mit denen die Update-Tests dem Gast die Adresse des
Update-Servers übergeben.

### 4. Das initrd

Das initrd ist klein und hat eine Aufgabe: die Root- und die `/usr`-Partition finden, einhängen und
übergeben. Es enthält glibc, die Bibliotheken von util-linux, busybox und systemd, mit `/init` als
Link auf systemd und `/etc/initrd-release`, das systemd sagt, dass es ein initrd ist. udev erzeugt
`/dev/disk/by-partlabel/*` (es liest Labels über libblkid), systemd hängt `/sysroot` und
`/sysroot/usr` anhand der Labels auf der Kommandozeile ein und wechselt das Root.

Das initrd braucht Benutzer und Gruppen, die seine Units nennen (`systemd-journal`, ...). Nichts in
ihm läuft, um sie anzulegen, also schreibt der Build sein `/etc/passwd` und `/etc/group` mit dem
`systemd-sysusers --root` der Toolbox, das nur `sysusers.d` liest und Dateien schreibt.

### 5. Das laufende System

systemd, jetzt PID 1 des echten Systems, startet `multi-user.target`:

- `/` ist die ext4-Root-Partition: `/etc`, `/var`, `/home`.
- `/usr` ist der schreibgeschützte erofs-Slot, den das UKI nannte: das gesamte Betriebssystem.
- `systemd-gpt-auto-generator` findet die ESP und hängt sie unter `/boot` ein.
- systemd-networkd und systemd-resolved bringen das Netzwerk hoch ([Netzwerk und Vertrauen](NetworkAndTrust-de)).
- dbus-broker betreibt den Systembus, und logind startet darauf.
- `systemd-boot-check-no-failures.service` läuft vor `boot-complete.target`, das entscheidet, ob
  dieser Boot zählt ([Updates](Updates-de#boot-zählung)).
- In einem Test-Boot meldet `boot-check` den Zustand und schaltet aus ([Tests](Testing-de#boot-check)).

## Erster Boot

Die Root-Partition kommt aus dem Build mit nur dem, was die Overlays in `/etc` ablegen. Beim ersten
Boot wendet systemd Presets an ([Images](Images-de#presets)), schreibt `/etc/machine-id` und legt
Benutzer aus `sysusers.d` an. `systemd-firstboot` ist maskiert: Seine Fragen (Locale, Zeitzone,
Root-Passwort) werden das Onboarding von eQuanticOS sein.
