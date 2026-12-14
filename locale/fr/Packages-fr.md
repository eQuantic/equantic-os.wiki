# Paquets

> 🌐 Cette page en : [English](Packages) · [Português](Packages-pt-BR) · [Español](Packages-es) · **Français** · [Deutsch](Packages-de)

Chaque recette du dépôt, à quoi elle sert, et comment sa source a été vérifiée. Le commentaire au-dessus
du `[source]` de chaque recette fait foi ; cette page les rassemble.

## Système de base

| Recette | Version | Sert à | Source vérifiée par |
|---|---|---|---|
| `filesystem` | 0.1 | la disposition racine et les liens symboliques du `/usr` fusionné | construit à partir du dossier de la recette |
| `linux-headers` | 7.3.8 | en-têtes du kernel pour glibc et tout ce qui est au-dessus | le `sha256sums.asc` signé de kernel.org |
| `linux` | 7.3.8 | le kernel : defconfig x86_64, `kvm_guest.config` et `equanticos.config` | le `sha256sums.asc` signé de kernel.org |
| `glibc` | 2.44 | la bibliothèque C et le chargeur dynamique | le même sha256 sur deux miroirs GNU |
| `gcc-runtime` | toolbox | `libgcc_s` et `libstdc++`, copiés depuis le compilateur de la toolbox ([stage 0](Toolbox-fr#stage-0)) | non téléchargé |
| `busybox` | 1.38.0 | le shell et de petits outils, jusqu'à ce que chacun soit remplacé | le sha256 publié par busybox.net |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (bibliothèques uniquement, pour l'instant) | le `sha256sums.asc` signé de kernel.org |
| `systemd` | 262.2 | init, udev, networkd, resolved, logind, sysupdate, systemd-boot, ukify ; les sessions PAM, en chargeant libpam pour une unit qui nomme `PAMName=` | l'archive de tag de GitHub ; pas de checksum publié, le même sur deux téléchargements |
| `expat` | 2.11.0 | un parseur XML, pour la configuration du lanceur du bus | signature de Sebastian Pipping, le mainteneur d'expat ; le sha256 correspond au digest de GitHub pour l'asset de la release |
| `dbus-broker` | 37 | le bus système D-Bus et celui de chaque utilisateur, avec la configuration du bus, les units `dbus.socket` et l'utilisateur `dbus` | signature de David Rheinsberg, le mainteneur de dbus-broker ; le sha256 correspond au digest de GitHub et au `.sha256sum` de la release elle-même |
| `libxcrypt` | 4.5.2 | libcrypt, le hachage des mots de passe, que glibc ne livre plus et dont le build de Linux-PAM a besoin | signature de Björn Esser, le mainteneur de libxcrypt, sa clé prise dans la release et sur son compte GitHub ; le sha256 correspond au digest de GitHub et au `.sha256sum` de la release elle-même |
| `linux-pam` | 1.7.4 | Linux-PAM, qui ouvre la session logind du compositeur ; sans `pam_unix` jusqu'à l'arrivée des mots de passe | signature de Dmitry V. Levin, un mainteneur de Linux-PAM ; le sha256 correspond au digest de GitHub pour l'asset de la release |

## Compression, TLS et confiance

| Recette | Version | Sert à | Source vérifiée par |
|---|---|---|---|
| `zlib` | 1.4 | compression | le sha256 publié par zlib.net |
| `xz` | 5.8.5 | compression | le même sha256 sur la release de GitHub et sur SourceForge |
| `openssl` | 3.5.10 | TLS, la branche à support long terme 3.5 | le sha256 publié par OpenSSL |
| `curl` | 8.24.0 | téléchargements HTTPS pour systemd-sysupdate | le même sha256 sur curl.se et sur la release de GitHub |
| `ca-certificates` | 2026-12-03 | l'ensemble de CA de Mozilla, tel qu'extrait par curl | le sha256 publié par curl.se |

## Signatures des mises à jour (GnuPG)

| Recette | Version | Sert à | Source vérifiée par |
|---|---|---|---|
| `libgpg-error` | 1.62 | la bibliothèque d'erreurs de GnuPG | le SHA1 publié par gnupg.org |
| `libgcrypt` | 1.12.5 | la cryptographie de GnuPG | le SHA1 publié par gnupg.org |
| `libassuan` | 3.0.2 | l'IPC de GnuPG | le SHA1 publié par gnupg.org |
| `libksba` | 1.9.2 | X.509 et CMS pour GnuPG | le SHA1 publié par gnupg.org |
| `npth` | 1.8 | les threads de GnuPG | le SHA1 publié par gnupg.org |
| `gnupg` | 2.5.24 | `gpg`, qui vérifie les manifestes de mise à jour | le SHA1 publié par gnupg.org |

## Graphismes et entrée

| Recette | Version | Sert à | Source vérifiée par |
|---|---|---|---|
| `libdrm` | 2.4.134 | kernel modesetting, pour Mesa (bibliothèque de base uniquement) | signature de Simon Ser, le mainteneur |
| `libffi` | 3.8.3 | appels dont la signature n'est connue qu'à l'exécution, pour libwayland | aucun checksum publié ; tous les fichiers qu'il partage avec la copie de Debian de l'arbre du tag sont identiques, hormis les fichiers générés |
| `wayland` | 1.26.0 | libwayland-client, -server, -egl, -cursor : ce sur quoi reposent les clients C et l'EGL de Mesa | sha256 publié et signature de Simon Ser |
| `wayland-protocols` | 1.50 | les protocoles au-delà du cœur (xdg-shell, linux-dmabuf...), en XML | sha256 publié et signature de Daniel Stone |
| `llvm-native` | 23.1.7 | les outils de LLVM pour la machine de build, jamais dans une image : `llvm-tblgen` et `llvm-min-tblgen` pour le build croisé de LLVM lui-même, et un `llvm-config` qui décrit le LLVM x86_64, ce par quoi le build de Mesa le trouve | signature de Douglas Yung, release manager de LLVM, contre les clés de releases.llvm.org ; le sha256 correspond au digest de GitHub pour l'archive de la release |
| `llvm` | 23.1.7 | LLVM pour x86_64, comme une seule bibliothèque partagée (`libLLVM`) avec la seule cible X86, pour llvmpipe | la même archive que `llvm-native` |
| `mesa` | 26.3.2 | GBM, EGL et OpenGL ES, avec llvmpipe (et `kms_swrast` sur les affichages qu'aucun pilote GPU ne prend en charge), et la plateforme Wayland d'EGL pour les clients | signature de Dylan Baker, release manager de Mesa |
| `libevdev` | 1.14.0 | périphériques evdev pour libinput | signature de Peter Hutterer |
| `mtdev` | 1.1.7 | périphériques multitouch du protocole A pour libinput | aucun checksum publié ; le même sha256 sur bitmath.org et dans la copie de Debian |
| `libinput` | 1.32.0 | claviers, souris, touchpads, tablettes | tag git signé par Peter Hutterer ; l'archive contient l'arbre du tag |
| `libxkbcommon` | 1.13.1 | keymaps | tag non signé ; l'arbre de l'archive correspondait au tarball `orig` de Debian |
| `xkeyboard-config` | 2.48 | les dispositions de clavier que lit libxkbcommon | signature de Sergey Udaltsov |
| `seatd` | 0.9.3 | libseat, via logind uniquement | tag non signé ; le même commit sur sr.ht et sur le miroir GitHub, et l'archive contient son arbre |
| `eqos-desktop` | 0.1.0 | `eqos-compositor`, son unit et son service PAM, et `probe-client` ([Graphismes](Graphics-fr)) | construit à partir de `desktop/` dans ce dépôt ; crates épinglées par `Cargo.lock` |
| `font-inter` | 4.1 | Inter, la police de l'interface : ses TrueType statiques Regular, Medium, SemiBold et Bold | pas de checksum publié ; le sha256 que le cask `font-inter` de Homebrew et le paquet `inter-font` d'Arch Linux enregistrent tous deux pour la même URL |
| `eqos-probes` | 1 | `probe-gl` et `probe-dmabuf`, les clients C du test desktop ([Graphismes](Graphics-fr#la-preuve)) | construit à partir du dossier de la recette |

## Configuration du kernel

`recipes/linux/equanticos.config` est fusionné par-dessus `x86_64_defconfig` et `kvm_guest.config`. La
recette échoue si Kconfig abandonne l'une de ses options :

| Groupe | Options |
|---|---|
| démarrage initramfs sur une console série | `BLK_DEV_INITRD`, `RD_GZIP`, `DEVTMPFS`, `DEVTMPFS_MOUNT`, `TMPFS`, `SERIAL_8250`, `SERIAL_8250_CONSOLE` |
| machines virtuelles | `VIRTIO_PCI`, `VIRTIO_BLK`, `VIRTIO_NET`, `VIRTIO_CONSOLE` |
| UEFI | `EFI`, `EFI_STUB` |
| ce dont systemd a besoin | `CGROUPS`, `MEMCG`, `FHANDLE`, `AUTOFS_FS`, `INOTIFY_USER`, `SIGNALFD`, `TIMERFD`, `EPOLL`, `UNIX`, `PROC_FS`, `SYSFS`, `TMPFS_POSIX_ACL`, `TMPFS_XATTR`, `SECCOMP`, `SECCOMP_FILTER` |
| démarrage disque | `EFI_PARTITION`, `EFIVAR_FS`, `VFAT_FS`, `NLS_CODEPAGE_437`, `NLS_ISO8859_1`, `EXT4_FS`, `EROFS_FS`, `BLK_DEV_NVME`, `SATA_AHCI` |
| credentials systemd via SMBIOS | `DMI_SYSFS` |
| graphismes | `DRM`, `DRM_VIRTIO_GPU` |
| entrée | `INPUT_EVDEV`, `VIRTIO_INPUT` |

## Comment un checksum est choisi

Par ordre de préférence :

1. Un checksum que le projet publie et signe (le `sha256sums.asc` de kernel.org, pour le kernel et
   util-linux).
2. Un checksum que le projet publie sur son site (busybox, zlib, OpenSSL, la liste SHA1 de gnupg.org) :
   le tarball doit lui correspondre, et son sha256 est épinglé.
3. Une signature détachée d'un mainteneur, vérifiée avec sa clé.
4. Un tag git signé, l'arbre de l'archive étant comparé à l'arbre du tag.
5. À défaut de tout cela, deux copies indépendantes qui concordent (deux miroirs, ou l'archive du projet
   et la copie de Debian), et le commentaire le dit.
