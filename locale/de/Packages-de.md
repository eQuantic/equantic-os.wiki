# Pakete

> 🌐 Diese Seite auf: [English](Packages) · [Português](Packages-pt-BR) · [Español](Packages-es) · [Français](Packages-fr) · **Deutsch**

Jedes Rezept im Repository, wofür es da ist und wie seine Quelle verifiziert wurde. Maßgeblich ist der
Kommentar über dem `[source]` jedes Rezepts; diese Seite fasst sie zusammen.

## Basissystem

| Rezept | Version | Wofür | Quelle verifiziert durch |
|---|---|---|---|
| `filesystem` | 0.1 | das Root-Layout und die Merged-`/usr`-Symlinks | aus dem Ordner des Rezepts gebaut |
| `linux-headers` | 7.3.8 | Kernel-Header für glibc und alles darüber | die signierte `sha256sums.asc` von kernel.org |
| `linux` | 7.3.8 | der Kernel: x86_64-defconfig, `kvm_guest.config` und `equanticos.config` | die signierte `sha256sums.asc` von kernel.org |
| `glibc` | 2.44 | die C-Bibliothek und der dynamische Loader | derselbe sha256 auf zwei GNU-Mirrors |
| `gcc-runtime` | Toolbox | `libgcc_s` und `libstdc++`, aus dem Compiler der Toolbox kopiert ([Stage 0](Toolbox-de#stage-0)) | nicht heruntergeladen |
| `busybox` | 1.38.0 | die Shell und kleine Werkzeuge, bis jedes ersetzt ist | der veröffentlichte sha256 von busybox.net |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (vorerst nur Bibliotheken) | die signierte `sha256sums.asc` von kernel.org |
| `systemd` | 262.2 | init, udev, networkd, resolved, logind, sysupdate, systemd-boot, ukify; PAM-Sitzungen, wobei libpam für eine Unit geladen wird, die `PAMName=` nennt | Tag-Archiv von GitHub; keine veröffentlichte Checksumme, bei zwei Downloads gleich |
| `expat` | 2.11.0 | ein XML-Parser, für die Konfiguration des Bus-Launchers | Signatur von Sebastian Pipping, dem Maintainer von expat; der sha256 stimmt mit dem Digest von GitHub für das Release-Asset überein |
| `dbus-broker` | 37 | der D-Bus-Systembus und der jedes Benutzers, mit der Bus-Konfiguration, den Units `dbus.socket` und dem Benutzer `dbus` | Signatur von David Rheinsberg, dem Maintainer von dbus-broker; der sha256 stimmt mit dem Digest von GitHub und der eigenen `.sha256sum` des Releases überein |
| `libxcrypt` | 4.5.2 | libcrypt, Passwort-Hashing, das glibc nicht mehr mitliefert und das der Build von Linux-PAM braucht | Signatur von Björn Esser, dem Maintainer von libxcrypt, dessen Schlüssel aus dem Release und aus seinem GitHub-Konto genommen wurde; der sha256 stimmt mit dem Digest von GitHub und der eigenen `.sha256sum` des Releases überein |
| `linux-pam` | 1.7.4 | Linux-PAM, das die logind-Sitzung des Compositors öffnet; ohne `pam_unix`, bis Passwörter kommen | Signatur von Dmitry V. Levin, einem Maintainer von Linux-PAM; der sha256 stimmt mit dem Digest von GitHub für das Release-Asset überein |

## Kompression, TLS und Vertrauen

| Rezept | Version | Wofür | Quelle verifiziert durch |
|---|---|---|---|
| `zlib` | 1.4 | Kompression | der veröffentlichte sha256 von zlib.net |
| `xz` | 5.8.5 | Kompression | derselbe sha256 im GitHub-Release und auf SourceForge |
| `openssl` | 3.5.10 | TLS, die Linie 3.5 mit Langzeitunterstützung | der veröffentlichte sha256 von OpenSSL |
| `curl` | 8.24.0 | HTTPS-Downloads für systemd-sysupdate | derselbe sha256 auf curl.se und im GitHub-Release |
| `ca-certificates` | 2026-12-03 | Mozillas CA-Set, wie von curl extrahiert | der veröffentlichte sha256 von curl.se |

## Update-Signaturen (GnuPG)

| Rezept | Version | Wofür | Quelle verifiziert durch |
|---|---|---|---|
| `libgpg-error` | 1.62 | die Fehlerbibliothek von GnuPG | die veröffentlichte SHA1 von gnupg.org |
| `libgcrypt` | 1.12.5 | die Kryptografie von GnuPG | die veröffentlichte SHA1 von gnupg.org |
| `libassuan` | 3.0.2 | die IPC von GnuPG | die veröffentlichte SHA1 von gnupg.org |
| `libksba` | 1.9.2 | X.509 und CMS für GnuPG | die veröffentlichte SHA1 von gnupg.org |
| `npth` | 1.8 | die Threads von GnuPG | die veröffentlichte SHA1 von gnupg.org |
| `gnupg` | 2.5.24 | `gpg`, das Update-Manifeste prüft | die veröffentlichte SHA1 von gnupg.org |

## Grafik und Eingabe

| Rezept | Version | Wofür | Quelle verifiziert durch |
|---|---|---|---|
| `libdrm` | 2.4.134 | Kernel-Modesetting, für Mesa (nur die Kernbibliothek) | Signatur von Simon Ser, dem Maintainer |
| `libffi` | 3.8.3 | Aufrufe, deren Signatur erst zur Laufzeit bekannt ist, für libwayland | keine Prüfsumme veröffentlicht; jede Datei, die er mit der Debian-Kopie des getaggten Baums teilt, ist gleich, abgesehen von generierten |
| `wayland` | 1.26.0 | libwayland-client, -server, -egl, -cursor: worauf C-Clients und das EGL von Mesa aufbauen | veröffentlichter sha256 und Signatur von Simon Ser |
| `wayland-protocols` | 1.50 | die Protokolle über den Kern hinaus (xdg-shell, linux-dmabuf...), als XML | veröffentlichter sha256 und Signatur von Daniel Stone |
| `llvm-native` | 23.1.7 | die Werkzeuge von LLVM für den Build-Rechner, nie in einem Image: `llvm-tblgen` und `llvm-min-tblgen` für den eigenen Cross-Build von LLVM, und ein `llvm-config`, das das x86_64-LLVM beschreibt, womit der Build von Mesa es findet | Signatur von Douglas Yung, einem LLVM Release Manager, gegen die Schlüssel auf releases.llvm.org; der sha256 stimmt mit dem Digest von GitHub für das Release-Asset überein |
| `llvm` | 23.1.7 | LLVM für x86_64, als eine gemeinsame Bibliothek (`libLLVM`) mit nur dem X86-Target, für llvmpipe | derselbe Tarball wie `llvm-native` |
| `mesa` | 26.3.2 | GBM, EGL und OpenGL ES, mit llvmpipe (und `kms_swrast` auf Displays, die kein GPU-Treiber beansprucht), und die Wayland-Plattform von EGL für Clients | Signatur von Dylan Baker, dem Release Manager von Mesa |
| `libevdev` | 1.14.0 | evdev-Geräte für libinput | Signatur von Peter Hutterer |
| `mtdev` | 1.1.7 | Multitouch-Protokoll-A-Geräte für libinput | keine Checksumme veröffentlicht; dasselbe sha256 auf bitmath.org und in der Kopie von Debian |
| `libinput` | 1.32.0 | Tastaturen, Mäuse, Touchpads, Tablets | signierter Git-Tag von Peter Hutterer; das Archiv enthält den getaggten Baum |
| `libxkbcommon` | 1.13.1 | Tastaturbelegungen | unsignierter Tag; der Baum des Archivs stimmte mit dem `orig`-Tarball von Debian überein |
| `xkeyboard-config` | 2.48 | die Tastaturlayouts, die libxkbcommon liest | Signatur von Sergey Udaltsov |
| `seatd` | 0.9.3 | libseat, nur über logind | unsignierter Tag; derselbe Commit auf sr.ht und im GitHub-Mirror, und das Archiv enthält seinen Baum |
| `eqos-desktop` | 0.1.0 | `eqos-compositor`, seine Unit und sein PAM-Dienst, und `probe-client` ([Grafik](Graphics-de)) | aus `desktop/` in diesem Repository gebaut; Crates durch `Cargo.lock` festgelegt |
| `font-inter` | 4.1 | Inter, die Schriftart der Oberfläche: ihr statisches TrueType Regular, Medium, SemiBold und Bold | keine Prüfsumme veröffentlicht; das sha256, das der Cask `font-inter` von Homebrew und das Paket `inter-font` von Arch Linux beide für dieselbe URL festhalten |
| `eqos-probes` | 1 | `probe-gl` und `probe-dmabuf`, die C-Clients des Desktop-Tests ([Grafik](Graphics-de#der-beweis)) | aus dem Ordner des Rezepts gebaut |

## Kernel-Konfiguration

`recipes/linux/equanticos.config` wird auf `x86_64_defconfig` und `kvm_guest.config` aufgespielt. Das
Rezept scheitert, wenn Kconfig eine ihrer Optionen verwirft:

| Gruppe | Optionen |
|---|---|
| initramfs-Boot auf einer seriellen Konsole | `BLK_DEV_INITRD`, `RD_GZIP`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `TMPFS`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` |
| virtuelle Maschinen | `VIRTIO_PCI`, `VIRTIO_BLK`, `VIRTIO_NET`, `VIRTIO_CONSOLE` |
| UEFI | `EFI`, `EFI_STUB` |
| was systemd braucht | `CGROUPS`, `MEMCG`, `FHANDLE`, `AUTOFS_FS`, `INOTIFY_USER`, `SIGNALFD`, `TIMERFD`, `EPOLL`, `UNIX`, `PROC_FS`, `SYSFS`, `TMPFS_POSIX_ACL`, `TMPFS_XATTR`, `SECCOMP`, `SECCOMP_FILTER` |
| Disk-Boot | `EFI_PARTITION`, `EFIVAR_FS`, `VFAT_FS`, `NLS_CODEPAGE_437`, `NLS_ISO8859_1`, `EXT4_FS`, `EROFS_FS`, `BLK_DEV_NVME`, `SATA_AHCI` |
| systemd-Credentials über SMBIOS | `DMI_SYSFS` |
| Grafik | `DRM`, `DRM_VIRTIO_GPU` |
| Eingabe | `INPUT_EVDEV`, `VIRTIO_INPUT` |

## Wie eine Checksumme gewählt wird

In der Reihenfolge der Präferenz:

1. Eine Checksumme, die das Projekt veröffentlicht und signiert (die `sha256sums.asc` von kernel.org,
   für den Kernel und util-linux).
2. Eine Checksumme, die das Projekt auf seiner Website veröffentlicht (busybox, zlib, OpenSSL, die
   SHA1-Liste von gnupg.org): Der Tarball muss ihr entsprechen, und sein sha256 wird festgelegt.
3. Eine abgetrennte Signatur eines Maintainers, mit dessen Schlüssel geprüft.
4. Ein signierter Git-Tag, wobei der Baum des Archivs mit dem Baum des Tags verglichen wird.
5. Ohne all das zwei unabhängige Kopien, die übereinstimmen (zwei Mirrors oder das Archiv des
   Projekts und die Kopie von Debian), und der Kommentar sagt es.
