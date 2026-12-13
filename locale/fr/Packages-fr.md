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
| `gcc-runtime` | toolbox | `libgcc_s`, copié depuis le compilateur de la toolbox ([stage 0](Toolbox-fr#stage-0)) | non téléchargé |
| `busybox` | 1.38.0 | le shell et de petits outils, jusqu'à ce que chacun soit remplacé | le sha256 publié par busybox.net |
| `util-linux` | 2.42.4 | libmount, libblkid, libuuid, libfdisk (bibliothèques uniquement, pour l'instant) | le `sha256sums.asc` signé de kernel.org |
| `systemd` | 262.2 | init, udev, networkd, resolved, sysupdate, systemd-boot, ukify | l'archive de tag de GitHub ; pas de checksum publié, le même sur deux téléchargements |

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
| `libdrm` | 2.4.134 | kernel modesetting (bibliothèque de base uniquement) | signature de Simon Ser, le mainteneur |
| `eqos-kms-probe` | 1 | la preuve KMS ([Graphismes](Graphics-fr)) | construit à partir du dossier de la recette |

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

## Comment un checksum est choisi

Par ordre de préférence :

1. Un checksum que le projet publie et signe (le `sha256sums.asc` de kernel.org, le sha512 signé de
   pixman).
2. Un checksum que le projet publie sur son site (busybox, zlib, OpenSSL, la liste SHA1 de gnupg.org) :
   le tarball doit lui correspondre, et son sha256 est épinglé.
3. Une signature détachée d'un mainteneur, vérifiée avec sa clé.
4. Un tag git signé, l'arbre de l'archive étant comparé à l'arbre du tag.
5. À défaut de tout cela, deux copies indépendantes qui concordent (deux miroirs, ou l'archive du projet
   et la copie de Debian), et le commentaire le dit.
